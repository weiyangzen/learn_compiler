# Research: sources/bpf-next/arch/parisc/include/asm/pdcpat.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/pdcpat.h`
Large PAT-PDC extension header with command IDs, capability bits, returned structure layouts, helper macros, and prototypes for PAT cell/CPU/PD/IO/memory services. It integrates heavily with 64-bit PAT systems; the main risk is that these packed layouts and bit interpretations are firmware-defined and not forgiving of change.
