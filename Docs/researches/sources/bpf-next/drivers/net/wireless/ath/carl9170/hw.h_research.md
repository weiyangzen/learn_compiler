# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/hw.h

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/hw.h`
- Purpose: master register map and low-level hardware constants for the AR9170/CARL9170 device.
- It defines base addresses and bitfields across many blocks: UART, timer, MAC, random number generator, GPIO, memory controller/SPI/EEPROM, interrupt controller, power/reset, USB controller, and PTA bridge. The MAC section is especially dense and feeds `mac.c`, `debug.h`, and `debug.c`.
- Memory-space constants (`AR9170_SRAM_OFFSET/SIZE`, `AR9170_PRAM_OFFSET/SIZE`) are security-relevant; `fw.c` uses them to validate firmware-supplied addresses.
- It also defines transport and capability constants: endpoint enums, TX queue enums, stream framing (`struct ar9170_stream`), beacon timing constant `CARL9170_PRETBTT_KUS`, ACK table sizing, and helper bitfield macros `SET_VAL`, `GET_VAL`, etc.
- Integration role: nearly every source file in this subset depends on this header, either for programming registers, validating addresses, or understanding queue/endpoint topology.
- Study notes: treat this as the hardware contract. The undocumented “magic” register values written in `mac.c` and `phy.c` only make sense relative to these field definitions.
