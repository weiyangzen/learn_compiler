# Research: sources/binutils-gdb/gdb/arch/arm.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arm.h`
- Purpose: main shared ARM architecture header: register numbers, breakpoint kinds, FP/M-profile enums, instruction macros, control-flow helper declarations, and target-description APIs.
- Important symbols: ARM register enums, condition constants/flags, Thumb-address macros, `BranchDest`, PAC/BTI macros, size constants, inline helpers `condition_always_true`/`insn_condition_always_true`.
- Dependencies/integration: central include for ARM stepping, unwinding, target-description, and register-layout code.
- Risks: heavy macro usage and hard-coded numbering make this an ABI contract; any mismatch with generated features or target regcache layout is high impact.
- Study notes: read together with `arm.c` and `arm-get-next-pcs.c`; this header defines the vocabulary those files operate on.
