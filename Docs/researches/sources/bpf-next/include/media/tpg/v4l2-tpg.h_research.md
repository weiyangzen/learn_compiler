# Research: sources/bpf-next/include/media/tpg/v4l2-tpg.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/tpg/v4l2-tpg.h`
Purpose: extensive API for the V4L2 test-pattern generator used by drivers and tests. It defines color/pattern/aspect/motion enums, exported color tables, the large mutable `struct tpg_data`, allocation/init/fill APIs, and many inline setters that lazily mark recalculation flags.  
Dependencies/integration: depends on V4L2 pixel/color metadata, memory allocation, and drivers using synthetic frame generation. Risk/study note: this is effectively a state machine; many setters only flip `recalc_*` flags, so correctness depends on later regeneration paths honoring those flags.
