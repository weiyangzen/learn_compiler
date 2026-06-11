# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/cfe.h`
- Purpose: shared RP1 CFE public header for format metadata and helper declarations.
- Important symbols: `enum cfe_remap_types`, `CFE_FORMAT_FLAG_*`, `struct cfe_fmt`, `cfe_default_format`, and lookup/remap helpers.
- Integration role: used by `cfe.c`, `csi2.c`, and `pisp-fe.c` to share format semantics.
- Study note: this header is intentionally small; runtime state structs are private to implementation files.
