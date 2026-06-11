# Research: sources/bpf-next/sound/soc/codecs/cirrus_legacy.h

Source group: `group-004273-8ddbf24617a2`
Grouped report: `Docs/researches/groups/group-004273-8ddbf24617a2_research.md`

## `sources/bpf-next/sound/soc/codecs/cirrus_legacy.h`
- Tiny helper header for older Cirrus parts: `cirrus_read_device_id()` bulk-reads three bytes from regmap and packs them into a 20-bit-style device ID layout.
- Integration is purely utility-level; it depends on `regmap_bulk_read()` and `ARRAY_SIZE`. Study note: the bit packing is the only real logic, so this file matters mainly when matching older Cirrus chip ID formats.
