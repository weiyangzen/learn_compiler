# Research: sources/bpf-next/arch/s390/boot/ipl_parm.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/ipl_parm.c`
- Purpose: manages stored IPL parameter blocks, early command-line assembly/parsing, facility overrides, and several preserved boot-state knobs.
- Important symbols/config: `parmarea` seeds the default command line; preserved globals include `zlib_dfltcc_support`, `ipl_block`, `__kaslr_enabled`, and `cmma_flag`; `store_ipl_parmblock()` uses `diag 0x308`; `setup_boot_command_line()` merges `parmarea` with IPL-provided data; `parse_boot_command_line()` handles `mem`, `vmalloc`, `dfltcc`, `facilities`, `debug-alternative`, `nokaslr`, `cmma`, `earlyprintk`, `bootdebug`, `loglevel`, and related flags.
- Dependencies: extensive boot headers plus EBCDIC conversion, facility bitmaps, UV/protected-virtualization checks, command-line parsing helpers, and IPL block format helpers.
- Integration/risk/study notes: this is the policy layer for early boot parameters; facility override parsing can deliberately clear required features and then revalidate them, and preserved-section globals imply this file participates in handoff across decompression/relocation stages.
