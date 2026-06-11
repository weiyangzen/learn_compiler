# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.h

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.h`
- **Purpose:** Public queue/doorbell interface for the HINIC3 NIC datapath.
- **Important symbols/config:** `struct hinic3_io_queue`, `struct hinic3_dyna_qp_params`, `struct hinic3_nic_io`, WQEBB size/shift constants, inline SQ CI/PI helpers, doorbell field macros, `hinic3_write_db()`.
- **Dependencies/integration:** Builds on `hinic3_wq.h`; consumed by TX/RX queue code and queue-context init. `cons_idx_addr` points into the coherent CI table allocated in `hinic3_nic_io.c`.
- **Risks/study notes:** `hinic3_write_db()` writes a packed 64-bit value via `writeq`; ordering and MMIO semantics matter. Doorbell address uses low PI bits as an address stride, so ring size/layout must match hardware expectations.
