# Research: sources/bpf-next/drivers/nvmem/microchip-otpc.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/microchip-otpc.c`
Purpose: read-only packetized OTP provider for Microchip SAMA7G5 OTPC.

Important symbols: `mchp_otpc_prepare_read()` loads an address and waits for the packet buffer; `mchp_otpc_init_packets_list()` scans headers at probe time to discover packet offsets and total logical size; `mchp_otpc_read()` interprets the NVMEM offset as a packet ID scaled by stride and then streams header/payload words.

Dependencies/integration: MMIO platform driver, NVMEM provider with `word_size = stride = 4`, and legacy fixed cell import.

Risks/study notes: the exported address model is unusual: offsets are packet identifiers, not a linear byte mapping of physical OTP. Consumers must understand the packet framing or reads will appear strange. Packet discovery stops when payload size becomes zero.
