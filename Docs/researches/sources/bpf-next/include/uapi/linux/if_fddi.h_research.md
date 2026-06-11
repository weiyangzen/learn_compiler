# Research: sources/bpf-next/include/uapi/linux/if_fddi.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_fddi.h`
Purpose: FDDI framing, size constants, frame-control masks, LLC/SNAP headers, and composite frame header definitions.
Important symbols: `FDDI_K_*` constants, FC-byte masks/values, structs `fddi_8022_1_hdr`, `fddi_8022_2_hdr`, `fddi_snap_hdr`, and `fddihdr`.
Dependencies/integration: Includes `<linux/types.h>`; used by packet parsers and networking code handling FDDI frames.
Risks/study notes: All public structs are packed, matching on-wire layout. Frame-control macros encode multiple bitfields, so decoding should use masks rather than magic values.
