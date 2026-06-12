# Research: sources/gcc/gcc/timevar.h

## Purpose

`timevar.h` is the public timing interface for GCC. It defines the timer ID enum, exposes the global timer singleton and timing entry points, and provides RAII wrappers that let callers time compiler regions without open-coded push/pop or start/stop pairs.

## Important APIs/Data Structures

- `timevar_time_def`: minimal timing payload with `uint64_t wall` and `size_t ggc_mem`.
- `timevar_id_t`: enum generated from `timevar.def`, bounded by `TV_NONE` and `TIMEVAR_LAST`.
- Globals:
  - `extern timer *g_timer`
  - `extern size_t timevar_ggc_mem_total`
- C-style timing functions:
  - `timevar_init`
  - `timevar_start` / `timevar_stop`
  - `timevar_cond_start` / `timevar_cond_stop`
  - inline `timevar_push` / `timevar_pop`
- `timer` class public API:
  - stack timing: `push`, `pop`
  - standalone timing: `start`, `stop`, `cond_start`, `cond_stop`
  - client items: `push_client_item`, `pop_client_item`
  - reporting: `print`, `make_json`
  - inspection: `get_topmost_item_name`
- RAII helpers:
  - `auto_timevar`
  - `auto_cond_timevar`

## Control Flow

The header establishes two usage models. Stack timing attributes elapsed time to the topmost timer and suspends the previous timer when a new one is pushed. Standalone timing tracks independent intervals that are not part of the nesting stack. The inline wrappers enforce the common fast path where `g_timer` is null: they simply do nothing unless timing was enabled.

The RAII classes encode intended usage. `auto_timevar` pushes in the constructor and pops in the destructor. `auto_cond_timevar` calls `cond_start` in construction, remembers whether the timer was already active, and only calls `cond_stop` during destruction when this instance performed the start.

## Dependencies

- `timevar.def` for enum generation.
- Forward declaration of `json::value` for JSON reporting without forcing all consumers to include the JSON implementation headers.
- GCC containers/types such as `hash_map` that are needed by private `timer` members.
- Runtime implementation in `timevar.cc`.

## Integration Points

- Any GCC subsystem can include this header and instrument work with named `timevar_id_t` values.
- `toplev` can manage compiler-wide `TV_TOTAL` lifetime through the exported functions and `g_timer`.
- Optimization passes can bind a `pass_data.tv_id` to a timer defined here through the generated enum.
- JIT-facing code can use `push_client_item` and `get_topmost_item_name` without extending `timevar.def`.

## Risks

- The global singleton design keeps overhead low when timing is disabled, but it also makes timer state process-global and not inherently thread-safe.
- The private `timer` layout exposes that child timing and named-item support use dynamic allocation; misuse during teardown or partial initialization could be fragile.
- `timevar_push` and `timevar_pop` are only backward-compatibility inlines; callers still need correct pairing discipline to avoid assertion failures in the implementation.
- `auto_timevar` and `auto_cond_timevar` intentionally delete copy construction, which prevents accidental double-pop patterns but means callers must respect object lifetime rules carefully.

## Test/Build Signals

- Successful expansion of `timevar.def` into `timevar_id_t` is the primary compile-time signal.
- The null-checking inline wrappers document the intended low-overhead disabled path and can be validated indirectly by builds that omit timing.
- RAII wrappers create straightforward hook points for pass-level timing and checking-enabled assertion coverage in `timevar.cc`.
