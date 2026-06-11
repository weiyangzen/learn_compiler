# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/hbm.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/hbm.h`
Purpose: HBM wire-format definitions and protocol constants for ISHTP. Important configuration/symbols: timeouts, HBM version numbers, command opcodes, packed message structs (`ishtp_msg_hdr`, connect/disconnect/property/DMA/system-state payloads), fixed client addresses, and `enum ishtp_hbm_state`.

Dependencies/integration: shared ABI contract for `hbm.c`, `client.c`, loader code, and any hardware-facing message formatting. Risks/study notes: this is binary-layout sensitive code (`__packed`, bitfields, DMA structs), so endianness/layout assumptions are critical; `ishtp_hbm_hdr()` centralizes common header initialization.
