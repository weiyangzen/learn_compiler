# Research: sources/bpf-next/arch/s390/kernel/diag/diag324.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/diag/diag324.c`
- Implements DIAG 0x324 power-information-block support: probes available subcodes at init, caches PIB length, fetches and caches readings, and serves length/data through ioctl helpers.
- Important pieces are the request/response unions, `struct pib`, global `pibdata`, delayed work for eventual buffer free, and `diag324_pibbuf()` / `diag324_piblen()`. Dependencies include SCLP, DIAG accounting, vmalloc, workqueues, and UAPI `asm/diag.h`; study note: `-EBUSY` is treated specially, allowing copyout of cached data even when a fresh reading is unavailable.
