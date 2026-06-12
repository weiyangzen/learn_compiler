# Research: sources/gcc/gcc/timevar.cc

## Purpose

`timevar.cc` implements GCC's timing subsystem. It owns the singleton `g_timer`, tracks wall-clock time plus garbage-collector allocation deltas, supports both stack-based nested timing and standalone timers, and emits human-readable and JSON timing reports. It also extends the timer stack with arbitrary named client items for JIT-facing callers.

## Important APIs/Data Structures

- `timer`: central stateful class for all timing operations.
- `timevar_time_def`: stores `wall` nanoseconds and `ggc_mem` allocation totals/deltas.
- `timer::timevar_def`: per-timer record with elapsed totals, standalone start time, name, `used` flag, `standalone` flag, and optional `children` timing breakdowns.
- `timer::timevar_stack_def`: linked-list node for the active timing stack.
- `timer::named_items`: lazily-created helper that maps arbitrary client item names to `timevar_def` entries and preserves insertion order for reporting.
- Global entry points:
  - `timevar_init`
  - `timevar_start` / `timevar_stop`
  - `timevar_cond_start` / `timevar_cond_stop`
  - `timer::push` / `timer::pop`
  - `timer::print`
  - `timer::make_json`
  - `print_time`

## Control Flow

Startup is lazy. `timevar_init` creates `g_timer` only when timing is requested. The `timer` constructor zeroes all accumulated state and fills timer names by expanding `timevar.def`.

For stack timing, `push_internal` snapshots the current time, attributes elapsed time since `m_start_time` to the previous stack top, and pushes a recycled or newly allocated `timevar_stack_def`. `pop_internal` snapshots again, attributes elapsed time to the popped timer, optionally records child time under the newly exposed parent when `time_report_details` is enabled, resets `m_start_time`, and recycles the stack node instead of freeing it.

For standalone timing, `start` and `stop` set and clear the `standalone` bit around a saved `start_time`. The conditional variants avoid double-starting a timer and let callers pair stop behavior with the boolean returned by `cond_start`.

For reporting, `print` first forces the current stack top to absorb any in-flight elapsed time, then prints nonzero timers, optional child rows, optional JIT client items, and a final `TOTAL` row. `validate_phases` runs afterward and asserts that timers whose names begin with `"phase "` do not exceed `TV_TOTAL`. JSON emission follows the same filtering rules, but computes `TOTAL` from `TV_TOTAL.start_time` to "now" instead of relying on a finished total timer.

## Dependencies

- `timevar.h` for public types and declarations.
- `timevar.def` for generated timer inventory and names.
- `options.h` for flags such as `time_report_details` and `flag_checking`.
- `json.h` for SARIF-oriented JSON emission.
- GCC utility/runtime support from `system.h`, `coretypes.h`, `hash_map`, `auto_vec`, and allocation helpers like `XNEW`.
- Host timing APIs via `clock_gettime` or `gettimeofday`.

## Integration Points

- The whole file assumes `TV_TOTAL` and phase timers defined in `timevar.def`.
- `toplev` can create, start, stop, print, and destroy `g_timer`, making this subsystem part of compiler process lifetime.
- Any pass or subsystem can use stack timing through `timevar_push`/`timevar_pop` or RAII wrappers declared in `timevar.h`.
- SARIF and other JSON-oriented diagnostics can consume `timer::make_json`.
- libgccjit-style client code can push named client items without extending the static `timevar.def` table.

## Risks

- Correctness depends on strict push/pop discipline; `timer::pop` asserts the expected top-of-stack timer.
- Standalone timers cannot be started twice concurrently; misuse triggers assertions.
- `named_items` compares raw `const char *` pointers rather than string contents, so callers must provide stable, identity-safe name pointers.
- Phase validation assumes all phase timers are mutually exclusive and named with the `"phase "` prefix; breaking either convention causes validation failure.
- Reporting mutates internal elapsed state by attributing currently running top-of-stack time before printing; that is intentional but makes `print` more than a pure observer.

## Test/Build Signals

- Build-time portability gates are visible through `HAVE_CLOCK_GETTIME`, `_POSIX_MONOTONIC_CLOCK`, and `HAVE_GETTIMEOFDAY`.
- Runtime behavior is clearly intended to be exercised by `-ftime-report` and detailed timing options referenced through `options.h`.
- `CHECKING_P` and `flag_checking` add explicit diagnostic text to reports, so checking-enabled builds expose extra signal.
- Assertions (`gcc_assert`, `gcc_unreachable`) are the main local correctness checks for stack discipline and phase accounting.
