# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-mci.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-mci.c`
- Purpose: shared microcode-command transport for MCI-based boards such as MAX SX8.
- Important symbols: global `mci_list`; `mci_reset()`; `ddb_mci_config()`; `_mci_cmd_unlocked()`; public `ddb_mci_cmd()`; `ddb_mci_attach()`.
- Behavior: groups multiple logical frontends onto a shared `mci_base` keyed by link or port, installs IRQ completion handler `mci_handler()`, serializes command execution with `mci_lock`, and copies frontend ops from a caller-provided `mci_cfg`.
- Dependencies/integration: used by `ddbridge-max.c` and implemented concretely by `ddbridge-sx8.c`; depends on `ddbridge_irq_set()` and MCI register definitions from `ddbridge-mci.h`.
- Risks/study notes: shared-base lifetime is refcounted manually via `base->count` and a global list, so release correctness depends on matching behavior in consumer drivers.
