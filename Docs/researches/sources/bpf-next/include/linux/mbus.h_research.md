# Research: sources/bpf-next/include/linux/mbus.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mbus.h`
Defines Marvell MBUS DRAM-window metadata and the public API for querying or programming MBUS decode windows. The main data shape is `struct mbus_dram_target_info` with up to four chip-select windows, plus helpers and configuration constants like `MVEBU_MBUS_PCI_IO`, `MVEBU_MBUS_NO_REMAP`, and `MVEBU_MBUS_MAX_WINNAME_SZ`.
Behavior is heavily gated by `CONFIG_PLAT_ORION` and `CONFIG_MVEBU_MBUS`, with stub fallbacks returning `NULL` or `-EINVAL` elsewhere. Integration role is SoC/platform support; risk is compile-time feature dependence and architecture-specific stubs that silently change available functionality.
