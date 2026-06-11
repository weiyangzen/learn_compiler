# Research: sources/bpf-next/include/uapi/sound/sfnt_info.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/sfnt_info.h`
Purpose: OSS-compatible soundfont patch and EMUX hwdep ABI definitions. Important symbols are patch operation types, rich voice/sample metadata structs, and EMUX ioctls; study the odd ioctl numbering at `0x84`, where `MEM_AVAIL` and `MISC_MODE` share the same command number, reflecting legacy ABI quirks.
