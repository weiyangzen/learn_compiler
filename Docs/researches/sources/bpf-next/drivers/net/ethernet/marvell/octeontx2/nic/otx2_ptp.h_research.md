# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.h

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.h`
- Small hardware-format adapter header for PTP timestamps plus exported init/query helpers.
- Important symbols: `otx2_ptp_convert_rx_timestamp()`, `otx2_ptp_convert_tx_timestamp()`, `cn10k_ptp_convert_timestamp()`.
- Dependencies: endian helpers and `NSEC_PER_SEC`; consumed by `otx2_ptp.c` and timestamping paths elsewhere.
- Integration role: isolates per-silicon timestamp wire formats so the runtime can choose the right converter during `otx2_ptp_init()`.
- Risks: these are low-level format contracts; any firmware/hardware format change breaks timestamp interpretation immediately. The OTX2 RX helper relies on big-endian reinterpretation of a raw `u64`.
- Study notes: OTX2 uses different RX and TX formats; CN10K/CN20K pack seconds in the upper 32 bits and nanoseconds in the lower 32 bits.
