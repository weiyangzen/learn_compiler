# Research: sources/bpf-next/arch/powerpc/platforms/pseries/vphn.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/vphn.c`
Decodes hypervisor VPHN associativity data from mixed 16/32-bit packed fields into the format used by `ibm,associativity`, with `hcall_vphn()` added only under `__KERNEL__`. It is intentionally dual-use code for kernel and selftests; the main study point is the encoding state machine in `vphn_unpack_associativity()`.
