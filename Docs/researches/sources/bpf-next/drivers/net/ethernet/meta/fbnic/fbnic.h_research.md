# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic.h`
- Purpose: central public header for the Meta `fbnic` driver, defining the device state struct, MMIO helpers, IRQ/service/PTP state, cached TCAM/programming state, and subsystem prototypes.
- Important symbols: `struct fbnic_dev` is the core runtime object; it holds BAR mappings (`uc_addr0/uc_addr4`), firmware mailbox/completion state, IRQ naming, heartbeat tracking, local TCAM/IP tables, queue counts, PTP state, stats, firmware log, MDIO bus, and power-save timeout. Inline helpers include `fbnic_present()`, `fbnic_wr32()`, `fbnic_rmw32()`, and firmware access wrappers.
- Dependencies: pulls in multiple fbnic sub-headers (`fbnic_csr.h`, `fbnic_fw.h`, `fbnic_fw_log.h`, `fbnic_hw_stats.h`, `fbnic_mac.h`, `fbnic_rpc.h`) plus Linux interrupt/PTP/workqueue/IO headers.
- Integration role: shared contract across essentially all `fbnic_*` compilation units named in the Makefile. It exposes allocation/devlink/IRQ/debug/PTP/MDIO/CSR APIs and common constants such as `FBNIC_MAX_NAPI_VECTORS`.
- Risks: `struct fbnic_dev` is broad and mutable; several fields are protected by specific locks (`fw_tx_lock`, `time_lock`) while others rely on READ/WRITE_ONCE style access. Cached hardware tables imply coherence risks if code bypasses the cache.
- Study notes: treat this as the structural map of the driver. The comments around lock coverage and the cached TCAM arrays are especially important for later concurrency review.
