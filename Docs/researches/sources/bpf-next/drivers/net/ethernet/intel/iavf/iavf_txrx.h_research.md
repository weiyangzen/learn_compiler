# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_txrx.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_txrx.h`
- Purpose: shared Tx/Rx constants, ring/container structures, descriptor-count helpers, and public datapath prototypes.
- Important symbols: interrupt/ITR constants (`IAVF_ITR_*`, `IAVF_ITR_DYNAMIC`), Tx flags, `struct iavf_tx_buffer`, `struct iavf_ring`, `struct iavf_ring_container`, `iavf_xmit_descriptor_count()`, `iavf_maybe_stop_tx()`, and `iavf_chk_linearize()`.
- Dependencies/configuration: pulls in `libie` packet-type constants and references `struct iavf_ptp *` for Rx timestamp integration.
- Integration role: defines the in-memory queue state shared between fast path, interrupt moderation logic, PTP, and virtchnl queue configuration.
- Risks: `struct iavf_ring` multiplexes Tx and Rx state via unions and flag bits, so misuse across directions is easy; queue accounting (`next_to_use`/`next_to_clean`) and descriptor availability math are central correctness points.
- Study notes: understanding `struct iavf_ring` is prerequisite for both `iavf_txrx.c` and `iavf_virtchnl.c`, because queue setup/configuration feeds directly into these fields.
