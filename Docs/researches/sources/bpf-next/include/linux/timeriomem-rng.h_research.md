# Research: sources/bpf-next/include/linux/timeriomem-rng.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timeriomem-rng.h`
- Purpose: platform-data/config struct for timer-IO-memory backed RNG devices.
- Important symbols: `struct timeriomem_rng_data` with MMIO `address`, sampling `period`, entropy `quality`.
- Dependencies: requires `__iomem` annotations from inclusion context.
- Integration role: board/driver glue describes how often to sample an MMIO timer source and how much entropy to credit.
- Risks/study notes: `quality` is entropy-per-1024-bits, so misconfiguration directly affects kernel RNG accounting.
