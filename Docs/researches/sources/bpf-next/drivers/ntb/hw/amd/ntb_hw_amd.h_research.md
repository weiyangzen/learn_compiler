# Research: sources/bpf-next/drivers/ntb/hw/amd/ntb_hw_amd.h

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/amd/ntb_hw_amd.h`
Header for the AMD NTB backend. It defines register offsets/bitfields, read64/write64 portability helpers, device descriptors, vector structs, and the main `struct amd_ntb_dev`.

Important symbols/configuration:
- Register map constants: control, scratchpads, BAR translation/limit, doorbells, interrupt status/mask, peer window offset.
- Link decoding macros: `NTB_LNK_STA_SPEED()`, `NTB_LNK_STA_WIDTH()`.
- `read64`/`write64` compatibility wrappers when `readq`/`writeq` are unavailable.
- `struct ntb_dev_data` describes per-device MW count/index and endpoint flag.
- `struct amd_ntb_dev` stores topology, link state, masks, ISR metadata, MMIO pointers, scratchpad offsets, heartbeat work, and debugfs entries.

Dependencies/integration:
- Shared by `ntb_hw_amd.c`; includes `linux/ntb.h` and `linux/pci.h`.

Risks:
- Register/bitfield definitions are the hardware ABI; any mistake here would silently corrupt driver behavior.
- `AMD_PEER_OFFSET` underpins peer MMIO mapping and is heavily trusted by the C file.

Study notes:
- Read this first when studying `ntb_hw_amd.c`; it explains the hardware vocabulary the implementation uses.
