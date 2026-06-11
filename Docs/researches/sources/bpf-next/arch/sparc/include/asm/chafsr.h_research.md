# Research: sources/bpf-next/arch/sparc/include/asm/chafsr.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/chafsr.h`
Purpose: exhaustive bit definitions for Cheetah/Jalapeno async fault status register. Important symbols: dozens of `CHAFSR_*`, `CHPAFSR_*`, `JPAFSR_*` flags and grouped masks like `CHAFSR_ERRORS`. Dependencies: error trap handlers and machine-check code. Integration role: hardware-decoding header for reporting and clearing CPU/system-bus ECC/protocol faults. Risks/study notes: comments are rich and effectively part of the spec; careful distinction between sticky bits, syndrome freeze/unfreeze, and AFAR ownership is critical.
