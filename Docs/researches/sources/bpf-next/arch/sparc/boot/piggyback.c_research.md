# Research: sources/bpf-next/arch/sparc/boot/piggyback.c

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/boot/piggyback.c`
Purpose: host utility that patches a SPARC a.out kernel image to embed/initrd metadata and append a compressed fs image. Important symbols: `align()`, `get_start_end()`, `get_hdrs_offset()`, `st4()`, `AOUT_TEXT_OFFSET`, `LOOKBACK`, `main()`. Dependencies: `System.map`, a.out image format, `HdrS` marker layout from early assembly, filesystem/stat APIs. Integration role: boot-time image post-processor used by `tftpboot.img` flow and SPARC PROM expectations. Risks/study notes: layout parsing is brittle by design; it assumes exact symbol names `_start/_end`, exact header marker placement, big-endian encoding, and 32-bit `unsigned int` size fields even in some 64-bit paths.
