# Research: sources/bpf-next/arch/s390/boot/ipl_data.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/ipl_data.c`
- Purpose: emits the on-disk/in-image IPL lowcore used for direct s390 boot loading.
- Important symbols: `struct ipl_lowcore` mirrors the lowcore region layout; `ipl_lowcore` in `.ipldata` contains initial PSW, the chained CCW program to read the rest of the boot image, disabled-wait new PSWs, and a special `svc_old_psw` pointing at `jump_to_kernel` for GDB symbol discovery.
- Dependencies: CCW command definitions, PSW layout, lowcore constants, and linker section placement.
- Integration/risk/study notes: this is effectively boot-image binary ABI; the comments explicitly note file-utility detection and IPL loader expectations, so byte-level layout stability matters.
