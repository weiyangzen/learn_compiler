# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.c`
- Purpose: debugfs reporting for ring state, IRQ counters, MAC filter contents, and NIC/reset state.
- Important symbols: `hbg_dbg_ring()`, per-file seq callbacks in `hbg_dbg_infos[]`, global root `hbg_dbgfs_root`, and init/register/unregister helpers.
- Dependencies/integration: reads driver/hardware state through `hbg_hw_*`, queue helpers from `hbg_txrx.h`, and `hbg_reg_read_field`; registered from `hbg_main.c`.
- Risks/study notes: read-only instrumentation, but it assumes `priv->vectors.info_array` and MAC table storage are initialized; `hbg_debugfs_init()` intentionally ignores failure because debugfs is non-critical.
