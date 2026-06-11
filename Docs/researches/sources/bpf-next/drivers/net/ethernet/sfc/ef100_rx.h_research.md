# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_rx.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rx.h`
- Purpose: public EF100 RX interface for the rest of the driver.
- Key symbols: declares `ef100_rx_buf_hash_valid()`, `efx_ef100_ev_rx()`, `ef100_rx_write()`, and `__ef100_rx_packet()`.
- Dependencies: includes `net_driver.h` for core driver types.
- Integration role: consumed by `efx.h` for indirect-call wiring and by EF100-specific setup code.
- Risks: no local guards beyond include guard; semantics of `__ef100_rx_packet()` are non-obvious unless paired with `efx_rx_flush_packet()` in `efx.h`.
- Study notes: read this header together with `efx.h` to see how generic RX code dispatches to EF100 implementations.
