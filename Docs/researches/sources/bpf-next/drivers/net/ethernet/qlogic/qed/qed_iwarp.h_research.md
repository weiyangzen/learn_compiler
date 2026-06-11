# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iwarp.h

Source group: `group-002618-ce53437fafb0`
Grouped report: `Docs/researches/groups/group-002618-ce53437fafb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iwarp.h`
- Purpose: public/internal iWARP declarations for the QED driver. It defines endpoint, listener, LL2-buffer, FPDU, and per-device iWARP state used by `qed_iwarp.c`.
- Important symbols/configuration:
  - QP and endpoint states: `enum qed_iwarp_qp_state`, `enum qed_iwarp_ep_state`.
  - Resource sizing: `QED_IWARP_PREALLOC_CNT`, LL2 queue sizes, `QED_IWARP_MAX_OOO`, `QED_IWARP_LL2_OOO_MAX_RX_SIZE`, `QED_MAX_PRIV_DATA_LEN`.
  - Main structures: `qed_iwarp_info`, `qed_iwarp_ep`, `qed_iwarp_listener`, `qed_iwarp_fpdu`, `qed_iwarp_ll2_buff`, `qed_iwarp_ll2_mpa_buf`.
  - API surface: setup/teardown, QP operations, connect/listen/accept/reject, RTR send, query.
- Dependencies:
  - Pulls in QED HW/SP headers and `linux/qed` RDMA-facing types indirectly via referenced structs/enums.
  - Exposes firmware-related unions like `union async_output` composed from iWARP EQE structures.
- Integration role:
  - Serves as the contract between iWARP implementation and the broader RDMA core in this driver.
  - Encodes the long-lived per-device state (`qed_iwarp_info`) that setup/start/async paths mutate.
- Risks:
  - `qed_iwarp_ep` carries both transport state and callback wiring; misuse after async completion would be high impact.
  - `qed_iwarp_ep_memory` hardcodes 512-byte private-data buffers, which constrains caller inputs.
- Study notes:
  - `qed_iwarp_info` is the main anchor: lists, LL2 handles, receive-window config, MPA mode/RTR prefs, and partial-FPDU scratch state all live there.
  - The header makes the split between connection-level `ep` objects and RDMA-level `qp` objects explicit.
