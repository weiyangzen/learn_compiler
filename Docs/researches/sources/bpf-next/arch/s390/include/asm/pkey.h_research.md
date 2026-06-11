# Research: sources/bpf-next/arch/s390/include/asm/pkey.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pkey.h`
In-kernel API for converting key blobs to protected keys. Main symbol is `pkey_key2protkey()` with output length/type and execution flags `PKEY_XFLAG_NOMEMALLOC` and `PKEY_XFLAG_NOCLEARKEY`. Integration is with the s390 pkey driver and crypto users that may forbid allocation during key derivation; risk is that callers must honor the no-allocation contract to avoid hidden I/O/memory activity in sensitive contexts.
