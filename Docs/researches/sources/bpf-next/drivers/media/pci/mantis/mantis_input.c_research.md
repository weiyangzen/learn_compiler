# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_input.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_input.c`
- **Purpose/integration:** IR input glue built on rc-core. `mantis_input_init()` allocates/registers an `rc_dev`, derives device names from board model + PCI name, and maps incoming UART scancodes through `mantis_input_process()`.
- **Risks/study notes:** `rc_map_name` is optional and falls back to `RC_MAP_EMPTY`. `mantis_input_exit()` calls both `rc_unregister_device()` and `rc_free_device()`; ownership semantics are worth checking against the rc-core API used by this kernel version.
