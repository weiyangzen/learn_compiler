# Research: sources/bpf-next/arch/m68k/include/asm/mcfsim.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcfsim.h`
Purpose: top-level selector for CPU-specific ColdFire SIM headers. Key symbols: `#include <asm/m52xxsim.h>` family plus optional `mcfintc.h`. Integration/risk/study: central compile-time dispatch point; many later headers depend on SIM register macros coming from here.
