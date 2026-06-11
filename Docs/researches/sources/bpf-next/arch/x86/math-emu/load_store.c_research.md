# Research: sources/bpf-next/arch/x86/math-emu/load_store.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/load_store.c`
- Purpose: Handles FPU memory-form instruction execution for loads, stores, environment save/restore, BCD, and control/status word transfer.
- Important symbols: `FPU_load_store()`, type tables `type_table`, `data_sizes_16`, `data_sizes_32`, and the `pop_0()` helper.
- Dependencies/integration: Depends on address-decoder output, protected-mode `access_limit`, format-specific load/store routines from `reg_ld_str.c`, and emulator status/control helpers.
- Risks/study notes: This is the second major integration hub after `fpu_entry.c`. Pop-on-success semantics are instruction-specific and explicitly modeled here.
