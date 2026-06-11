# Research: sources/bpf-next/include/linux/platform_data/mlxcpld.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mlxcpld.h`
Purpose: Mellanox CPLD I2C mux platform data. Key symbols: `struct mlxcpld_mux_plat_data` with channel IDs, adapter count, select-register address/size, opaque handle, and `completion_notify`. Integration role is instantiating CPLD-backed mux adapters and notifying platform code when done. Risks/study: callback receives parent and adapter array; registration order and channel numbering are board topology-critical.
