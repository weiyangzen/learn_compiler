# Research: sources/bcc/src/lua/bcc/vendor/posix.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/vendor/posix.lua`
Purpose: small LuaJIT FFI wrapper for selected POSIX/Linux timing and CPU-count functions.

Important symbols/configuration: defines `CLOCK` constants; exports `time_ns(clock)`, `sleep(seconds, clock)`, `cpu_count()`, and `tonumber64(n, base)`. It conditionally avoids redeclaring `clock_*` functions if `syscall` is already present.

Dependencies/integration: uses LuaJIT `ffi`; optional coexistence with `syscall`. Serves as low-level OS utility glue for other Lua code.

Risks: `sleep()` appears incorrect: `math.modf(seconds)` returns a fractional part in seconds, but `tv_nsec` is assigned `ns / 1e9` instead of `ns * 1e9`. `tonumber64()` returns cdata from `strtoull`, not a Lua number.

Study notes: `time_ns()` defaults to `CLOCK.MONOTONIC_RAW`, which is appropriate for interval measurement. This module is intentionally narrow and Linux-specific.
