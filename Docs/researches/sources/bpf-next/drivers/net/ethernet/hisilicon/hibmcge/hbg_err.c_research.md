# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_err.c`
- Purpose: reset/rebuild and PCI AER integration for `hibmcge`.
- Important symbols: `hbg_rebuild()` reruns hardware init and restores user config; `hbg_reset_prepare()`/`hbg_reset_done()` gate reset state and event notification; `hbg_err_reset()` performs rtnl-protected close/reset/reopen; `hbg_set_pci_err_handler()` installs AER callbacks.
- Dependencies/integration: uses `hbg_hw_init()`, `hbg_hw_event_notify()`, MAC filter/pause restoration, PCI error handling, and netdev attach/detach semantics.
- Risks/study notes: resets are refused while the interface is up unless `hbg_err_reset()` first closes it; state-bit ordering is important because delayed work and PCI callbacks can race; restore logic assumes filter table index 0 always holds host MAC.
