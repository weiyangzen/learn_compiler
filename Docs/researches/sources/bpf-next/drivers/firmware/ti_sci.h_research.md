# Research: sources/bpf-next/drivers/firmware/ti_sci.h

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/ti_sci.h`
- Purpose: packed wire-format definitions for the TI SCI mailbox protocol used by `ti_sci.c`.
- Important symbols/config: message IDs for generic/device/clock/LPM/RM/IRQ/NAVSS/UDMAP/processor control; `struct ti_sci_msg_hdr` with request/response flag bits; packed request/response structs for each command family; capability bits such as `MSG_FLAG_CAPS_LPM_PARTIAL_IO`, `MSG_FLAG_CAPS_LPM_DM_MANAGED`, `MSG_FLAG_CAPS_IO_ISOLATION`.
- Dependencies/integration: consumed directly by the driver as binary ABI. The `__packed` layouts, `u8/u16/u32/u64` field widths, and `GENMASK*`-based bit definitions are the contract with firmware.
- Risks/study notes: several requests use 8-bit IDs with `255` as an escape to 32-bit extension fields (`clk_id_32`, `parent_id_32`), which callers must mirror exactly. `valid_params` bitfields are part of the ABI for IRQ/ring/UDMAP requests. This header mixes older `TI_SCI_MSG_*` and newer `TISCI_MSG_*` names for some UDMAP commands, so symbol selection matters when tracing call sites.
