# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-debugfs.h

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-debugfs.h`
Purpose: debugfs public interface for DPAA2 Ethernet. Important symbols: `struct dpaa2_debugfs` holding a directory dentry and conditional prototypes/stubs for init/exit/add/remove helpers. Dependencies/integration: used by the main DPAA2 driver to make debugfs optional under `CONFIG_DEBUG_FS`. Risks: none beyond standard conditional-compilation behavior. Study notes: this is a thin wrapper header; real logic lives in `dpaa2-eth-debugfs.c`.
