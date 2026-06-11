# Research: sources/bpf-next/drivers/input/rmi4/rmi_f34.h

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f34.h`
- Purpose: shared ABI/config header for F34 flashing logic, especially the v7 image/container format.
- Important symbols: command/status constants for v5 and v7, on-flash structure layouts (`struct partition_table`, `struct container_descriptor`, `struct image_header_10`, `struct rmi_f34_firmware`), runtime state carriers `struct f34v5_data`, `struct f34v7_data`, `struct f34_data`.
- Dependencies: endian-aware kernel integer types and `BIT()`.
- Integration role: contract between `rmi_f34.c` and `rmi_f34v7.c`, and documentation-by-structure for Synaptics firmware image parsing.
- Risks: this file encodes binary layout assumptions; any mismatch in packed structure interpretation directly affects firmware parsing/programming.
- Study notes: the container and partition enums are the key vocabulary for understanding v7 flashing flow.
