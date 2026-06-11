# Research: sources/bpf-next/tools/perf/util/s390-cpumsf-kernel.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/s390-cpumsf-kernel.h`
- Purpose: shared layout/constants for s390 CPU Measurement Sampling Facility AUX trace pages.
- Important symbols: `S390_CPUMSF_PAGESZ`, `S390_CPUMSF_DIAG_DEF_FIRST`, sample entry structs `hws_basic_entry`, `hws_diag_entry`, `hws_combined_entry`, and trailer `hws_trailer_entry`.
- Dependencies/config: architecture ABI header for AUX decoder.
- Integration role: exact binary schema consumed by `s390-cpumsf.c` when validating, dumping, and synthesizing samples from AUX data.
- Risks: heavy bitfield use plus big-endian on-wire layout require careful byte-swapping and host-endian fixups.
- Study notes: trailer carries descriptor sizes and timestamp/base-clock metadata used for chronological synchronization.
