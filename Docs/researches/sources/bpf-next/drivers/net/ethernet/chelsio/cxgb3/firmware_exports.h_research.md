# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/firmware_exports.h

Source group: `group-002430-2b840a6f6ff1`
Grouped report: `Docs/researches/groups/group-002430-2b840a6f6ff1_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/firmware_exports.h`
- Purpose: shared firmware ABI constants for work request opcodes, queue/context numbering, and encoded firmware version fields.
- Important symbols/configuration: `FW_WROPCODE_*` enumerates host-to-firmware WR types for forwarding, offload, RDMA, tunnel, management, and ULP traffic. `FW_WR_SIZE` and `FW_WR_NUM` bound host-generated WR size and in-flight depth; `FW_T3_WR_NUM` vs `FW_N3_WR_NUM` is compile-time selected through `N3`.
- Queue/context layout: `FW_TUNNEL_*`, `FW_CTRL_*`, `FW_OFLD_*`, `FW_RI_*`, `FW_RX_PKT_*`, and `FW_WRC_NUM` encode firmware-visible SGE egress context and token/TID numbering. Driver code in `cxgb3_main.c` and `cxgb3_offload.c` uses these constants when building WRs or RDMA contexts.
- Version packing: `S_/M_/V_/G_` macros for `FW_VERSION_TYPE`, `MAJOR`, `MINOR`, and `MICRO` are used to decode values surfaced by firmware and displayed in ethtool or logs.
- Integration role: this file is effectively an ABI dictionary between software and the T3 firmware image. Any change here would have binary compatibility impact.
- Risks: constants must stay synchronized with actual firmware behavior; wrong opcode or context base values would break queue programming or WR routing in non-obvious ways.
- Study notes: pair this with `t3_cpl.h` for packet format and with `cxgb3_main.c` WR emitters like `send_pktsched_cmd()` or `init_tp_parity()` to see concrete usage.
