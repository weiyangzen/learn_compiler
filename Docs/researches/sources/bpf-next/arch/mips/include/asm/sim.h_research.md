# Research: sources/bpf-next/arch/mips/include/asm/sim.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sim.h`
- Purpose: emits assembly trampolines that save callee-saved “static” registers before tail-jumping into another symbol, split for 32-bit and 64-bit builds.
- Important symbols: `save_static_function(symbol)` macro, `PT_R*` offsets from `asm-offsets.h`, and stringification helpers `__str/__str2`.
- Integration: used where assembly wrappers must preserve register state across entry paths, likely in simulator/firmware glue or exception-related code.
- Risks/study notes: correctness depends entirely on `PT_R*` offsets matching the active `pt_regs` layout. This macro injects global symbols into `.text`, so duplicate use on the same symbol name would collide.
