# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-std.c

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-std.c`
- Purpose: parses and formats V4L2 video standard bitmasks into driver-specific readable tokens.
- Important symbols/configuration: grouped standard masks (`CSTD_PAL`, `CSTD_NTSC`, etc.), mapping tables `std_groups[]` and `std_items[]`, parser `pvr2_std_str_to_id`, formatter `pvr2_std_id_to_str`, usable-mask helper `pvr2_std_get_usable`.
- Dependencies: V4L2 standard bit definitions, kernel string/memory helpers.
- Integration role: used by control conversion paths for standard-mask controls in the hardware layer and sysfs.
- Risks: parser is strict about formatting and token names; unsupported combinations return failure rather than partial parsing.
- Study notes: the string form is `GROUP-item/item;GROUP-item`, and formatting is designed to round-trip with the parser.
