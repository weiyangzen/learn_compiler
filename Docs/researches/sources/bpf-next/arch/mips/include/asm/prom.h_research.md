# Research: sources/bpf-next/arch/mips/include/asm/prom.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/prom.h`
- Purpose: thin interface for MIPS PROM / device-tree initialization and machine-name management.
- Key symbols: `device_tree_init()`, `__dt_setup_arch()`, `__dt_register_buses()`, `mips_get_machine_name()`, `mips_set_machine_name()`.
- Dependencies/integration/risk: `CONFIG_USE_OF` toggles between real DT hooks and a stub; depends on bootinfo/OF setup. Risk is minimal here; the main point is that DT enablement changes the boot path materially.
