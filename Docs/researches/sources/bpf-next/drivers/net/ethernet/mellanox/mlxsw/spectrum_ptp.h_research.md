# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.h

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.h`
- Purpose: public PTP interface with `CONFIG_PTP_1588_CLOCK`-guarded real implementations and no-op / `-EOPNOTSUPP` fallbacks.
- Important symbols: declarations for clock init/fini, ptp init/fini, receive/transmit handlers, hwtstamp get/set, shaper work, timestamp info queries, and Spectrum-1 stats helpers.
- Dependencies: device/rhashtable headers and broader Spectrum types; fallback paths call generic Rx delivery or free SKBs.
- Integration role: isolates the rest of the driver from build-time PTP configuration, allowing callers to use a uniform API.
- Risks: callers must tolerate `NULL` clock/state and `-EOPNOTSUPP` when PTP is disabled in the kernel config.
- Study notes: the fallback inline behavior shows the non-PTP packet path expectations: Rx packets are passed through, Tx skbs are freed, and no timestamp work remains.
