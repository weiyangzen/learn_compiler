# Research: sources/bpf-next/include/linux/hil.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hil.h`
- Purpose: protocol/specification header for HP-HIL devices, including wire encoding, loop commands, identify/describe records, locale tables, keycode maps, and poll record formats.
- Important symbols: timing constants, bit-position enums for wire and packet layouts, error/control bits, `hil_packet`, `enum hil_command`, many `HIL_IDD_*`/`HIL_EXD_*` parser macros, locale map, keycode tables for sets 1 and 3, and poll-record flags.
- Dependencies/integration: includes `asm/types.h`; meant for HIL controller/MLC drivers and input translation layers.
- Risks: extremely macro-heavy parsing with pointer arithmetic on packet arrays; several helpers assume callers pass correctly ordered/unpacked packet buffers. One macro references `HIL_IDD_IOD_NPROMPT_MASK`, which is not defined in this file, so consumers must verify build context.
- Study notes: this file is equal parts protocol constants and decoding cookbook; the IDD/EXD macros are the most important for understanding device capability discovery.
