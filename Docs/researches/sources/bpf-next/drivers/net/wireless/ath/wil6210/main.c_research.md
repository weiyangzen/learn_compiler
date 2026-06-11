# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/main.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/main.c`
- Core driver lifecycle and hardware control: module parameters, safe 32-bit MMIO copy helpers, memory-access gating, disconnect/recovery flows, boot/reset sequencing, firmware loading, VIF restoration, HALP voting, and TX/RX op selection.
- Important configuration knobs: `debug_fw`, `oob_mode`, `no_fw_recovery`, `mtu_max`, `rx_ring_order`, `tx_ring_order`, `bcast_ring_order`, `rx_ring_overflow_thrsh`. Important entry points: `wil_priv_init/deinit()`, `wil_reset()`, `__wil_up()` / `__wil_down()`, `wil_refresh_fw_capabilities()`, `wil_halp_vote/unvote()`.
- Depends heavily on WMI, boot-loader register formats, firmware loader, interrupt subsystem, TX/RX ops (legacy vs EDMA), cfg80211/netdev state, platform ops, and PM helpers.
- Integration role is the main state machine between PCI probe, netdev open/stop, suspend/resume, firmware crash recovery, and multi-VIF connection management.
- Risks: reset mixes mutexes, `mem_lock`, IRQ masking, NAPI state, workqueues, and hardware-version-specific register recipes. Many fields in `wil->status` are used as cross-file synchronization flags, so sequencing bugs are high-impact.
- Study notes: `wil_memcpy_fromio_32()` / `wil_memcpy_toio_32()` explain the driver-wide avoidance of normal `memcpy_*io`; `wil_mem_access_lock()` is the shared guard used by debugfs and other late MMIO paths.
