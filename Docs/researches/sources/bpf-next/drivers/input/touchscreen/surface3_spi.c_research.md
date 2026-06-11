# Research: sources/bpf-next/drivers/input/touchscreen/surface3_spi.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/surface3_spi.c`
- Purpose: SPI driver for Surface 3 N-trig/Microsoft touchscreen and pen, exposing separate touch and pen input devices.
- Key symbols/config: fixed 264-byte packet reads; packet type `0xd2` is touch and `0x16` is pen; touch packets carry up to 13 finger records and pen packets carry pressure/tool state with rubber detection.
- Dependencies/integration: SPI mode 0, two reset/power GPIOs acquired by index, threaded IRQ, ACPI match `"MSHW0037"`, MT slot assignment for touch and direct-pointer pen input.
- Risks/study notes: packet framing is hard-coded via a magic header and undocumented status bits; no explicit checksum/length validation beyond header/type; power sequencing simply toggles both GPIOs with delays, so device-specific timing assumptions are embedded.
