# Research: sources/bpf-next/arch/x86/math-emu/reg_ld_str.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_ld_str.c`
Purpose: bulk of x87 memory transfer and format conversion: load/store extended, double, single, integer, and packed BCD, plus env save/restore and integer rounding. Important symbols: `FPU_load_*`, `FPU_store_*`, `FPU_round_to_int()`, `fldenv()`, `FPU_frstor()`, `fstenv()`, `fsave()`, `FPU_tagof()`. Dependencies/integration: deeply tied to user-memory access macros (`FPU_get_user`, `FPU_put_user`, `copy_*_user`, `FPU_access_ok`), status/control-word exception state, register constants, normalization, and emulator global state (`top`, tag word, instruction/operand addresses). Risks: this is one of the highest-risk files because it mixes user access, host endianness assumptions, x87 architectural corner cases, and masked/unmasked exception semantics; study denormal store paths, empty-register masked responses, and env format differences between 16-bit/32-bit modes first.
