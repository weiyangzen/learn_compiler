# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mcu.h

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mcu.h`
Purpose: MT7603 MCU wire-format and command ID definitions. It defines packed TX/RX MCU headers, queue IDs, firmware base address, query/set types, and command/event enums for firmware download and runtime control.

Integration role: consumed by `mt7603/mcu.c` when constructing packets and selecting command IDs. Study note: the packed/aligned layout is binary-interface critical; fields like `seq`, `cid`, `ext_cid`, and `ext_cid_ack` map directly to the response-matching logic in `mt7603_mcu_parse_response`.
