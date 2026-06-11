# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc.h`
- Purpose: primary internal header for the `igc` driver, defining adapter/ring/buffer/timestamp/filter structures, driver-wide constants, feature flags, and cross-file APIs.
- Important symbols/config: `struct igc_adapter`, `struct igc_ring`, `struct igc_tx_buffer`, `struct igc_tx_timestamp_request`, PTP/AF_XDP/TSN-related fields, queue/ring sizing constants, latency constants, and ring flag helpers like `IGC_RING_FLAG_AF_XDP_ZC`.
- Dependencies/integration role: central contract for all `igc` compilation units; integrates Linux netdev, XDP, PTP, traffic scheduling, and hardware-specific `igc_hw.h` abstractions.
- Risks/study notes: this header encodes a very large feature surface in one adapter struct; multiple locks protect different domains (`stats64_lock`, `ptp_tx_lock`, `tmreg_lock`, `qbv_tx_lock`, `nfc_rule_lock`, `ptm_lock`), so concurrent behavior is nontrivial; several inline helpers assume descriptor and RSS layouts from `igc_base.h`.
