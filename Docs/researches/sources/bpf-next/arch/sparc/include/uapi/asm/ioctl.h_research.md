# Research: sources/bpf-next/arch/sparc/include/uapi/asm/ioctl.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/ioctl.h`
Purpose: SPARC ioctl bitfield encoding/decoding. Important symbols: `_IOC_*` bit widths/shifts/masks, constructors, and SPARC-specific decode helpers where DIR overlaps SIZE. Integration/risk/study: this encoding is ABI-defining for every SPARC ioctl; `_IOC_SIZE()` has custom logic because `_IOC_NONE` overlaps size bits.
