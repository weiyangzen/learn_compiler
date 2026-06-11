# Research: sources/bpf-next/tools/perf/util/s390-cpumcf-kernel.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/s390-cpumcf-kernel.h`
- Purpose: shared layout/constants for s390 CPU Measurement Counter Facility raw counter-set data.
- Important symbols: event IDs like `PERF_EVENT_CPUM_CF_DIAG`, `PERF_EVENT_PAI_*`, and packed bitfield structs `cf_ctrset_entry` and `cf_trailer_entry`.
- Dependencies/config: architecture-specific ABI header, consumed by raw-dump/auxtrace code.
- Integration role: defines the binary format perf decodes from s390 counter raw samples and trailer records.
- Risks: bitfield layout is architecture/compiler sensitive; consumers must endian-swap fields explicitly, which visible code does.
- Study notes: counter-set numbering constants (`CPUMF_CTR_SET_*`) map into raw counter naming logic later.
