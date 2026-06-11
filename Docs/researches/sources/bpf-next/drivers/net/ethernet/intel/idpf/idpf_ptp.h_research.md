# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ptp.h

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_ptp.h`
- Purpose: public PTP data structures, access-mode enums, timestamp bookkeeping types, and build-time stubs when `CONFIG_PTP_1588_CLOCK` is disabled.
- Important symbols: `struct idpf_ptp`, `struct idpf_ptp_dev_clk_regs`, `enum idpf_ptp_access`, Tx timestamp tracker types (`idpf_ptp_tx_tstamp`, `idpf_ptp_vport_tx_tstamp_caps`), `idpf_ptp_info_to_adapter`, and the inline feature predicates `idpf_ptp_is_vport_tx_tstamp_ena` / `idpf_ptp_is_vport_rx_tstamp_ena`.
- Dependencies/integration: consumed by the ethtool/timestamp netdev hooks, the TX/RX fast path, capability negotiation code, and adapter/vport lifecycle code.
- Risks/study notes: `idpf_ptp_vport_tx_tstamp_caps` ends with a flexible array, so allocator sizing is critical; the non-PTP stubs collapse many operations to `-EOPNOTSUPP` or no-op, which simplifies call sites but means feature probing must not assume `adapter->ptp` exists.
