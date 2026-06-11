# Research: sources/bpf-next/arch/powerpc/sysdev/ipic.h

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/ipic.h`
- Purpose: private IPIC definitions shared by `ipic.c`.
- Key symbols/config: `NR_IPIC_INTS`, external IRQ numbering constants, priority/control bit macros, `struct ipic`, and per-source metadata `struct ipic_info`.
- Dependencies/integration/risks: header encodes the source-numbering contract consumed by `ipic.c`; any mismatch with hardware docs would affect all mask/ack/priority operations.
