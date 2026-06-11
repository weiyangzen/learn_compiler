# Research: sources/bpf-next/tools/usb/usbip/src/usbip_network.h

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_network.h`
**Purpose:** usbip protocol definitions and transport declarations. **Important symbols:** `struct op_common`, opcode constants, request/reply structs for import/export/devlist/devinfo/crypkey, `PACK_OP_*` macros, transport function prototypes. **Dependencies/integration:** shared ABI surface between client and daemon; packed structs matter for compatibility. **Risks/study notes:** many PDU structs intentionally omit flexible trailing interface arrays in comments, so call sites must know exact framing rules.
