# Research: sources/bpf-next/arch/parisc/math-emu/denormal.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/denormal.c`
- Purpose: runtime helpers to denormalize already-produced single/double results and apply final rounding/flag updates after underflow handling.
- Important symbols/deps: `sgl_denormalize`, `dbl_denormalize`, `Sgl_denormalize`/`Dbl_denormalize` macros from headers, `Rounding_mode` conventions, and increment helpers. Risk/study notes: these are thin wrappers around header macros, so most logic lives in macro expansions; correctness depends on carrying `guardbit`, `stickybit`, and sign separately.
