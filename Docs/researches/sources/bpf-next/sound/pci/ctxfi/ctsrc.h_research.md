# Research: sources/bpf-next/sound/pci/ctxfi/ctsrc.h

Source group: `group-004243-c7f14ae2ca92`
Grouped report: `Docs/researches/groups/group-004243-c7f14ae2ca92_research.md`

## `sources/bpf-next/sound/pci/ctxfi/ctsrc.h`
- Purpose: declarations for SRC/SRCIMP resource objects, descriptors, ops, and manager APIs.
- Important symbols: `SRC_STATE_*`, `SRC_SF_*`, `enum SRCMODE`, `struct src`, `struct src_desc`, `struct src_mgr`, `struct srcimp`, `struct srcimp_desc`, `struct srcimp_mgr`.
- Integration/study notes: this header defines the main DSP-routing abstractions used elsewhere in `ctxfi`; `msr` and `multi` fields are central to interleave/conjugate behavior.
