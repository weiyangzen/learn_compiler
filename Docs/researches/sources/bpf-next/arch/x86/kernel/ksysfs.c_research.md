# Research: sources/bpf-next/arch/x86/kernel/ksysfs.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/ksysfs.c`
- Purpose: sysfs exposure of x86 boot parameters and linked `setup_data` records under `/sys/kernel/boot_params`.
- Key symbols/config: `version_show`, `boot_params_data_read`, `get_setup_data_paddr()`, `get_setup_data_size()`, `type_show()`, `setup_data_data_read()`, `create_setup_data_nodes()`, `boot_params_ksysfs_init()` via `arch_initcall`.
- Dependencies/integration: mirrors the debugfs functionality but through kobjects, attribute groups, and bin_attributes; traverses `boot_params.hdr.setup_data` and resolves `SETUP_INDIRECT`.
- Risks/study notes: `data_attr.size` is a single static `bin_attribute` field rewritten per node creation, so all nodes share one size descriptor at runtime; code compensates in read path with explicit bounds, but the sysfs reported size may be fragile for multiple nodes.
