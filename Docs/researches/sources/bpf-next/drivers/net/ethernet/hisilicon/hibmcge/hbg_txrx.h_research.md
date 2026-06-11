# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_txrx.h`
- Purpose: small datapath helper header for frame-length/fifo queries and txrx lifecycle prototypes.
- Important symbols/config: inline `hbg_spec_max_frame_len()`, `hbg_get_spec_fifo_max_num()`, `hbg_fifo_is_full()`, `hbg_get_queue_used_num()`, and exported `hbg_net_start_xmit()`/`hbg_txrx_init()`/`hbg_txrx_uninit()`.
- Dependencies/integration: bridges `hbg_common` device specs with `hbg_hw` fifo reporting.
- Risks/study notes: queue accounting helper uses `READ_ONCE` and modulo arithmetic, so callers should not assume lock-based consistency.
