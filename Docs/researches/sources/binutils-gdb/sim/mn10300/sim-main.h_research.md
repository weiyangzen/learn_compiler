# Research: sources/binutils-gdb/sim/mn10300/sim-main.h

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/mn10300/sim-main.h`
- Purpose: MN10300 simulator main include wrapper and hook definition point.
- Important symbols/config: disables `SIM_ENGINE_HALT_HOOK`; maps generic `SIM_CORE_SIGNAL` to `mn10300_core_signal`; conditionally includes `sim-fpu.h`, `sim-signal.h`, and `mn10300-sim.h` only when compiling generated support/semantics/decode/engine files.
- Dependencies: generic simulator basics/base headers plus the MN10300 core-signal function.
- Integration role: the generated code includes this header, so it is the bridge that injects MN10300-specific behavior into the common sim framework.
- Risks: conditional include behavior is compile-unit sensitive; missing or mismatched preprocessor symbols would change available declarations.
- Study notes: the comment documents a known igen limitation: target-specific headers are injected here instead of per-generated-file source templates.
