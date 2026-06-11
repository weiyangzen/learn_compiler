# Research: sources/bpf-next/drivers/net/ethernet/cavium/thunder/q_struct.h

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/thunder/q_struct.h`
Hardware ABI header for Thunder queue descriptors, CQEs, SQ subdescriptors, and queue config register bitfields.

Important symbols/configuration: descriptor enums such as `cqe_type`, `sq_subdesc_type`, `cpi_algorithm_type`, `rss_algorithm_type`; wire-format structs `cqe_rx_t`, `cqe_send_t`, `sq_hdr_subdesc`, `sq_gather_subdesc`, `rbdr_entry_t`; queue config bitfield structs `rq_cfg`, `cq_cfg`, `sq_cfg`, `rbdr_cfg`, `qs_cfg`.

Dependencies/integration: this file is consumed directly by queue code and indirectly by the VF driver. It is effectively the software definition of what the NIC DMA engine and queue registers expect.

Risks: all structs are endian-conditional bitfields, so correctness depends on exact compiler/kernel bitfield conventions; any change here is ABI-breaking for hardware interaction; mixed semantic duplicates exist (`CQ_RX_ERROP_*` and `CQE_RX_ERR_*`) and require careful use.

Study notes: treat this as protocol documentation. When reading queue code, keep this open to decode fields like `subdesc_cnt`, `tso_start`, `rb*_ptr`, and `send_status`.
