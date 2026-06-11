# Research: sources/bpf-next/arch/csky/kernel/atomic.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/atomic.S`
Implements `csky_cmpxchg` trap-based atomic compare-exchange, with an LL/SC path under `CONFIG_CPU_HAS_LDSTEX` and a fallback plain load/store path otherwise. It manually saves EPC/EPSR/USP around privileged execution and returns via `rte`. Integration is low-level atomics and page-fault fixups (`fault.c` references fallback labels); risk is exception-state handling and the non-LDSTEX path’s reliance on external serialization/trap context.
