# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_eqs.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_eqs.h`
- **Purpose:** Defines EQ register bitfields, event/queue enums, queue element structs, EQ runtime structures, and public init/register/free APIs.
- **Important symbols/config:** Bitfield helpers for AEQ/CEQ control and consumer index registers; limits `HINIC_MAX_AEQS`, `HINIC_MAX_CEQS`; event IDs like `HINIC_MBX_FROM_FUNC`, `HINIC_MSG_FROM_MGMT_CPU`, `HINIC_CEQ_CMDQ`.
- **Core types:** `struct hinic_eq` carries MMIO-facing state, queue geometry, DMA page arrays, IRQ naming, and deferred execution objects. `struct hinic_aeqs` and `struct hinic_ceqs` add callback tables.
- **Dependencies/integration:** Shared by EQ implementation, mailbox, mgmt, and command queue code for event IDs and callback APIs.
- **Risks/study notes:** `struct hinic_ceq_cb.ceqe_state` is typed as enum but treated as a bitmask state field. Event numbering is hardware ABI and must match CEQE/AEQE decoding.
