# Research: sources/bpf-next/arch/sparc/kernel/head_64.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/head_64.S`
Purpose: SPARC64 boot entry, PROM interaction, initial remapping, CPU-family feature detection, trap-table install, and inclusion of major low-level assembly subsystems. Important symbols: `_start`, `sparc64_boot`, PROM string/data buffers, `is_sun4v`, `sun4v_chip_type`, `sun4u_init`, `niagara_tlb_fixup`, `setup_trap_table`, `setup_tba`, `tlb_type`, and the large include set (`etrap_64.S`, `ttable_64.S`, `hvcalls.S`, etc.). Dependencies: Open Firmware CIF, MMU/LSU/DCU/DCR registers, patchable copy/page/cache ops, later C boot helpers (`prom_init`, `start_early_boot`). Integration role: determines platform/hypervisor mode, maps the kernel at `KERNBASE`, classifies CPU family for runtime patching, initializes trap handling, then hands off to early C boot. Risks/study notes: many code paths are position-independent before remap; the comments about trap-table/TSB placement and branch reach are important binary-layout constraints.
