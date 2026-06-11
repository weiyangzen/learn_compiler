# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_tx.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_tx.h`
- Purpose: TX utility API declarations and the small HTT TX completion status struct.
- Important symbols:
  - `struct ath12k_dp_htt_wbm_tx_status` with `acked`/`ack_rssi`;
  - public helpers for encap type, native-wifi header adjustment, TID lookup, metadata alignment, payload alignment, TX desc allocation/release, and txbuf free.
- Dependencies: `core.h`.
- Integration role: header surface for TX helpers consumed by the rest of ath12k datapath.
- Risks: minimal; it mostly exposes utility entry points whose semantics are defined in `dp_tx.c`.
- Study notes: note that `ath12k_dp_tx_put_bank_profile()` is declared here but not shown in the provided implementation subset.
