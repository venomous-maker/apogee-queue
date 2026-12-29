# Changelog

Every release of apogee-queue, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.5.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.5.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later (variadic methods).

### Dispatching

- `queue.chain(new Fetch(url), new Parse())`, `queue.batch(...)`, `queue.bulk(...)`
  and `job.withBackoff(10, 60)`: the items written out, or spread from an array
  (`chain(...jobs)`), beside the forms that take an `Array`.
- Encoding a job runs 7% fewer instructions.

### Workers

- **Fixed: a signal stopped only one thread of `workConcurrently`** (`queue:work
  --threads=N`): whichever thread read SIGTERM stopped, and the others worked on
  until they were killed. The parent reads signals now, for all of them.
- **Fixed: `workConcurrently` waited for ever for a thread that ended on an
  exception.** The others work on, and the exception is thrown (a `StateError`)
  when they have stopped.
- `workConcurrently` adds up `stats.counts` and `stats.runtime` too, so
  `averageMs(name)` works after it. It gave 0.
- `shouldQuit` and `paused` are properties over atomics: they were plain fields
  read and written by several threads.

### Tests

- The Redis test starts its own `redis-server`. Without `REDIS_URL` it used
  database 9 of whatever ran on port 6379.

## 0.4.0 (2026-12-11)

### Requirements

- Needs grav 1.17.0 or later.

### Jobs

- `job.context()`: the attempt's `Context`, which ends at the job's timeout (and
  is cancelled when the worker gives up on it). A job that passes it to database,
  Redis or HTTP calls, or sleeps on it, stops when its time is up instead of
  running on unseen on the abandoned runner thread.

### Tracing

- Dispatching inside a span records a `publish <queue>` producer span and puts
  its `traceparent` in the payload. Workers run each attempt in a
  `process <queue>` consumer span continuing that trace (a trace of its own when
  there was none), with messaging attributes, the job's name and attempt, and
  failed when the attempt fails. Workers with no exporter run as before.

## 0.3.5 (2026-12-10)

- `runAfterResponse` returns at once when no job waits, without taking the
  manager's lock or making a new list: the HTTP kernel calls it after every
  request, on every thread.

## 0.3.4 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-support 0.2.1, apogee-container 0.2.1, apogee-events 0.2.1, grav-cache 0.2.5.

## 0.3.3 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of grav-cache, grav-redis.

## 0.3.2 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of grav-cache, grav-db.

## 0.3.1 (2026-11-25)

### Dependencies

- Uses grav-cache 0.2.2 (from their GitHub tags).

## 0.3.0 (2026-11-20)

### Added

- Job events (`JobQueued`, `JobProcessing`, `JobProcessed`, `JobReleased`,
  `JobFailed`) carry the job's `payload` (its data, tags, tries, pushed time),
  for dashboards and monitoring; `JobQueued` from `bulk()` has the job's id.
- Workers sharing a cache can be paused and continued together:
  `Worker.signalPause(cache)`, `Worker.signalContinue(cache)`,
  `Worker.isPausedIn(cache)` (checked about once a second).

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 releases of grav-cache and grav-redis.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of grav-cache, grav-orbit, grav-db (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Queues for [Apogee](https://github.com/venomous-maker): jobs that run later, on workers.
