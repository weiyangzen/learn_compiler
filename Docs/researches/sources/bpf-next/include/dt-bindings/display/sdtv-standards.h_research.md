# Research: sources/bpf-next/include/dt-bindings/display/sdtv-standards.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/display/sdtv-standards.h`
Purpose: DT-visible SDTV standard bitmask definitions aligned with V4L2 analog TV standard bits. Important symbols are individual `SDTV_STD_*` bits for PAL/NTSC/SECAM variants and aggregate masks like `SDTV_STD_PAL`, `SDTV_STD_NTSC`, `SDTV_STD_SECAM`, `SDTV_STD_525_60`, and `SDTV_STD_625_50`. Dependencies/integration: display/video drivers and DT properties can exchange standards as bitmasks compatible with V4L2 userspace ABI. Risks/study notes: the header explicitly requires sync with `videodev2.h`; any divergence would create silent interoperability bugs.
