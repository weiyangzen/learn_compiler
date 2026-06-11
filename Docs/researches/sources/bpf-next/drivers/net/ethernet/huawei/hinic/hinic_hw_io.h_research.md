# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_io.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_io.h`
- **Purpose:** Declares IO-layer constants, doorbell allocator structures, the `hinic_func_to_io` aggregate, and exported IO init/QP APIs.
- **Important symbols/config:** Doorbell/page-size constants, `enum hinic_db_type`, `enum hinic_io_path`, and the `hinic_nic_cfg` mutex-protected configuration cache.
- **Core types:** `struct hinic_func_to_io` is the main datapath container: CEQs, WQ allocator, SQ/RQ WQ arrays, QPs, doorbell mapping, command queue area, CI memory, VF state, and NIC config state.
- **Dependencies/integration:** Sits between device-level code (`hinic_hw_dev.c`) and queue-level code (`hinic_hw_qp.c`, CMDQ layer).
- **Risks/study notes:** This structure is large and lifetime-sensitive; many members are only valid after specific init stages. The command queue DB area array is sized by `HINIC_MAX_CMDQ_TYPES`, reinforcing the current single-command-queue assumption.
