# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_cmdq.h

Source group: `group-002469-5f7d2045cdc1`
Grouped report: `Docs/researches/groups/group-002469-5f7d2045cdc1_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_cmdq.h`
- **Purpose:** Public definitions for command queue layout, queue context encoding, buffer sizes, and exported command queue APIs.
- **Important symbols/config:** Bitfield helpers for command queue context pages/blocks, saved ARM metadata, and doorbell layout; `HINIC_CMDQ_BUF_SIZE` and `HINIC_CMDQ_MAX_DATA_SIZE` constrain command payload size.
- **Core types:** `struct hinic_cmdq_buf` wraps DMA-able command buffers; `struct hinic_cmdq_ctxt` is the FW-programmed queue context; `struct hinic_cmdq` stores runtime queue state including completion/error pointer tables; `struct hinic_cmdqs` groups pool, WQ backing, and queue instances.
- **Dependencies:** Includes `hinic_hw_if.h` and `hinic_hw_wq.h`; enum values such as `enum hinic_mod_type` are consumed by higher-level code sending device commands.
- **Integration role:** Shared ABI-ish contract between command queue implementation, mailbox validation (`hinic_hw_mbox.c` checks VF-provided cmdq context), and IO initialization.
- **Risks/study notes:** `done` and `errcode` are stored as arrays of pointers rather than embedded objects, so lifetime/slot ownership is critical. Single queue type is encoded in `enum hinic_cmdq_type`, but APIs are written as if more may exist later.
