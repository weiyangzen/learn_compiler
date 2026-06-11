# Research: sources/bpf-next/include/linux/crc8.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crc8.h`
Full CRC8 helper API: table sizing macros, table population for LSB/MSB bit orders, streaming `crc8()`, and validation conventions (`CRC8_INIT_VALUE`, `CRC8_GOOD_VALUE`). It is reusable across protocols but easy to misuse if the table polynomial/bit order does not match the wire format.
