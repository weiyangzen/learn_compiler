# Research: sources/bpf-next/arch/arm/nwfpe/fpa11.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpa11.c`
Purpose: core NWFPE state initialization and top-level instruction-class dispatch. Important symbols: `resetFPA11`, `SetRoundingMode`, `SetRoundingPrecision`, `nwfpe_init_fpa`, and `EmulateAll`; `resetFPA11` seeds `fpsr` with `FP_EMULATOR | BIT_AC`. Dependencies/integration: depends on opcode masks from `fpopcode.h`, thread-local `FPA11` state, and downstream `EmulateCPDT/CPDO/CPRT`. Risks/study notes: dispatch only recognizes coprocessors 1 and 2 plus specific CPDT/CPDO/CPRT encodings, so unsupported opcodes cleanly fall back to undef handling.
