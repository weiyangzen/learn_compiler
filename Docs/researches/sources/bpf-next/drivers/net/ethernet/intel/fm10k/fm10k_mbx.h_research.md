# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_mbx.h

Source group: `group-002484-54edfbd4f617`
Grouped report: `Docs/researches/groups/group-002484-54edfbd4f617_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_mbx.h`
- Purpose: mailbox ABI/config header defining register addresses, message header layouts, state enums, error codes, FIFO sizing, operation vectors, and the `fm10k_mbx_info` control structure.
- Important symbols/configuration: PF/VF header fields are encoded with `FM10K_MSG_HDR_FIELD_SET/GET`; switch-manager headers use `SM_TAIL/SM_VER/SM_HEAD/SM_ERR`; FIFO sizes are fixed at `FM10K_MBX_TX_BUFFER_SIZE` 512 DWORDs and `FM10K_MBX_RX_BUFFER_SIZE` 128 DWORDs; mailbox states are `CLOSED`, `CONNECT`, `OPEN`, `DISCONNECT`.
- Dependencies: includes `fm10k_type.h` and `fm10k_tlv.h`; exposes init APIs `fm10k_pfvf_mbx_init` and `fm10k_sm_mbx_init` consumed by the rest of the driver.
- Integration role: this file is the mailbox contract shared by the transport implementation and higher-level users, and it encodes hardware-visible register layout plus software-visible state/accounting fields.
- Risks and study notes: many algorithms in `fm10k_mbx.c` assume buffer sizes and mailbox lengths are power-of-two-style masks; the documented PF/VF and HNI/SM formats are useful when auditing bitfield manipulation or debugging mailbox corruption.
