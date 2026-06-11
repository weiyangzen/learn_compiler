# Research: sources/binutils-gdb/sim/or1k/cpuall.h

Source group: `group-000632-edaad79e4915`
Grouped report: `Docs/researches/groups/group-000632-edaad79e4915_research.md`

## `sources/binutils-gdb/sim/or1k/cpuall.h`

- Purpose: top-level OR1K simulator CPU-family aggregation header. It selects the concrete generated CPU headers for builds that want OR1K support and provides fallback generic `argbuf`/`scache` definitions when no concrete CPU is requested.
- Important symbols/configuration:
  - `#ifdef WANT_CPU_OR1K32BF` includes `eng.h`, `cpu.h`, and `decode.h` for the OR1K32BF target.
  - Declares two machine descriptors: `extern const SIM_MACH or32_mach;` and `extern const SIM_MACH or32nd_mach;`.
  - Under `#ifndef WANT_CPU`, defines minimal generic `struct argbuf` and `struct scache` shells matching the common base layout.
- Dependencies:
  - Depends on build-time feature macros `WANT_CPU_OR1K32BF` and `WANT_CPU`.
  - Expects `SIM_MACH`, `IADDR`, and `IDESC` types from surrounding simulator headers.
  - Pulls in the target-specific generated headers when enabled.
- Integration role:
  - Acts as the include entry point for shared simulator code that must compile both with and without a specific OR1K CPU family selected.
  - Exposes machine descriptors used to register/select supported OR1K machine variants.
  - Keeps common code compilable by preserving the base `argbuf`/`scache` ABI even when target-specific decode state is absent.
- Risks:
  - Conditional duplication of `argbuf`/`scache` means layout assumptions must stay synchronized with the real target-specific definitions.
  - Build behavior depends heavily on preprocessor configuration; wrong `WANT_CPU*` settings can silently change which structures and declarations are visible.
  - Only `or1k32bf` is visible here; any assumptions about other families should be avoided.
- Study notes:
  - Treat this file as build glue, not architecture logic.
  - The key thing to verify when tracing simulator wiring is which translation units compile with `WANT_CPU_OR1K32BF` versus only `WANT_CPU`.
  - The `or32_mach` and `or32nd_mach` declarations suggest at least two OR1K machine profiles, with the detailed differences defined elsewhere.
