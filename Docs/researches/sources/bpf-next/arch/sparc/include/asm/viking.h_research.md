# Research: sources/bpf-next/arch/sparc/include/asm/viking.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/viking.h`
Purpose: GNU/Viking MMU/cache/control definitions plus cache, breakpoint, parity, and hardware-probe helpers. It defines control-register bits, cache-tag layout, inline flush/unlock ops, breakpoint register access, D-cache ptag reads, MXCC parity-disable sequencing, and `viking_hwprobe()` which walks SRMMU levels via ASI probes. Integration is with Viking/MXCC-specific cache/MMU management on sparc32; risk is high due to raw ASI transactions, parity-control side effects, and probe logic that fabricates addresses from mixed page-table levels.
