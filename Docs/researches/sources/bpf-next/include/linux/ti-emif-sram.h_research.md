# Research: sources/bpf-next/include/linux/ti-emif-sram.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/ti-emif-sram.h`
- Purpose: TI AM33xx EMIF suspend/resume SRAM support structures and assembly-offset generation.
- Important symbols: `struct emif_regs_amx3`, `ti_emif_pm_data`, `ti_emif_pm_functions`, `ti_emif_asm_offsets()`, APIs `ti_emif_copy_pm_function_table()` and `ti_emif_get_mem_type()`.
- Dependencies: `kbuild.h` for `DEFINE/BLANK`, packed/aligned layout, genalloc pool.
- Integration role: captures EMIF register state and function-pointer offsets in a form consumable by SRAM-resident low-level power-management code and generated assembly constants.
- Risks/study notes: packed/aligned structs and emitted offsets are ABI-like contracts with assembly/SRAM blobs; any field reordering changes generated constants and suspend/resume behavior.
