# Research: sources/bpf-next/arch/s390/kernel/diag/diag310.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/diag/diag310.c`
- Implements `/dev/diag` ioctls for DIAG 0x310 memory-topology queries: retrieve supported subcodes, topology stride, required buffer length for a nesting level, and the topology map itself.
- Key symbols are the request/response unions, `diag310_check_features()`, cached helpers `memtop_get_stride_len()` / `memtop_get_page_count()`, and exported ioctl backends `diag310_memtop_*`. Dependencies include SCLP feature bits, DIAG accounting, `test_bit_inv`, vmalloc, and UAPI `asm/diag.h`; visible design risk is static caching with no invalidation and a two-step user ABI where the ioctl argument contains a separate userspace destination address.
