# Research: sources/bpf-next/arch/mips/kernel/vdso.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/vdso.c`
- Purpose: initialize MIPS VDSO image page arrays and map VDSO, VVAR, optional GIC user page, and optional FP delay-slot emulation page into new processes.
- Important symbols/config: `init_vdso_image()`, `init_vdso()`, `vdso_base()`, `arch_setup_additional_pages()`, `VDSO_NR_PAGES == __VDSO_PAGES`; ABI variants behind `CONFIG_MIPS32_O32` and `CONFIG_MIPS32_N32`.
- Dependencies/integration: uses `struct mips_vdso_image`, `vdso_install_vvar_mapping()`, `_install_special_mapping()`, `io_remap_pfn_range()`, `mips_gic_present()`, `mips_gic_base`, and `current->thread.abi->vdso`.
- Risks/study notes: cache-color alignment for aliasing D-caches is a key correctness detail. Mapping layout changes affect user ABI and timekeeping. The static `gic_mapping.pages` placeholder plus remap sequence is unusual and worth tracing with surrounding vm code before changes.
