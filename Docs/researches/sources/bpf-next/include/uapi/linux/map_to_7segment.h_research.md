# Research: sources/bpf-next/include/uapi/linux/map_to_7segment.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/map_to_7segment.h`
- Purpose: 7-segment analogue of the previous header: ASCII-to-segment lookup utilities and default maps.
- Important symbols: `BIT_SEG7_*`, `struct seg7_conversion_map`, `map_to_seg7()`, `SEG7_CONVERSION_MAP`, `SEG7_DEFAULT_MAP`, `MAP_ASCII7SEG_ALPHANUM`, `MAP_ASCII7SEG_ALPHANUM_LC`.
- Dependencies/configuration: lightweight header needing only `linux/errno.h`.
- Integration role: used by display drivers or user-customizable sysfs mappings for seven-segment devices.
- Risks: purely table-driven and lossy by nature; many symbols/letters are only approximated on 7 segments. Out-of-range chars return `-EINVAL`.
- Study notes: unlike the 14-segment variant, this table stores host-endian bytes directly and is simpler to consume.
