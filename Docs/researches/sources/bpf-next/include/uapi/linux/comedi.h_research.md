# Research: sources/bpf-next/include/uapi/linux/comedi.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/comedi.h`
Purpose: major userspace ABI for COMEDI measurement/control devices, spanning device discovery, synchronous instructions, async commands, buffer control, ranges, routing, counter/timer configuration, and many board-family constants. Important symbols: version/device constants, channel packing macros (`CR_PACK`, `CR_*`), instruction and trigger constants, subdevice flags/types, extensive config enums (`configuration_ids`, device route IDs, digital trigger ops), ioctl set `COMEDI_*`, and core structs such as `comedi_insn`, `comedi_cmd`, `comedi_subdinfo`, `comedi_devinfo`, `comedi_bufinfo`. Dependencies/integration: character-device ioctl ABI for COMEDI drivers; later sections encode National Instruments, Amplicon, and other hardware routing/source identifiers that higher-level libraries map to board capabilities. Risks/study notes: very broad header with multiple sub-ABIs layered over time, including deprecated aliases and vendor-specific numeric spaces; many fields are in/out and pointer-bearing, and correct interpretation depends on prior capability queries and subdevice flags.
