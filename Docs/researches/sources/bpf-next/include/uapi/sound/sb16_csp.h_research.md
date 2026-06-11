# Research: sources/bpf-next/include/uapi/sound/sb16_csp.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/sb16_csp.h`
Purpose: UAPI for SB16/AWE32 CSP microcode loading and runtime control. Important ABI points are mode/format/rate bitmasks, large `snd_sb_csp_microcode`, and the manual `_IOC()` definition for `LOAD_CODE` to bypass ioctl size-limit issues on some architectures; this is legacy and size-sensitive.
