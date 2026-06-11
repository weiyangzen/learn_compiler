# Research: sources/binutils-gdb/sim/example-synacor/sim-main.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/example-synacor/sim-main.c`
- Purpose: full instruction interpreter for the example Synacor ISA, plus CPU init and PC access hooks.
- Important symbols/config: helpers `register_num` and `interp_num` decode the ISA’s literal/register encoding; `step_once` implements opcodes `0..21`; `initialize_cpu` resets registers and places the synthetic stack at `0x80000`; `pc_get`/`pc_set` bind into the sim core.
- Dependencies/integration: uses sim-core memory APIs, trace macros, simulator I/O helpers, and `sim_engine_halt`; is driven by `interp.c`’s run loop.
- Risks: several ISA errors described in comments are not fully guarded in code (e.g. visible lack of explicit empty-stack checks for `POP`/`RET`, and `%` division by zero paths are unchecked); behavior is acceptable for an example but not hardened.
- Study notes: guest addresses are stored as 16-bit words and shifted left by one when used as byte addresses; input `'Q'` is a simulator convenience escape, not an ISA feature.
