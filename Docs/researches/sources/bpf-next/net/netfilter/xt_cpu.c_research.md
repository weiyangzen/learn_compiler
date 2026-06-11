# Research: sources/bpf-next/net/netfilter/xt_cpu.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_cpu.c`
- Purpose: simple `cpu` match that tests the current processing CPU.
- Key symbols: `cpu_mt()` compares `info->cpu` to `smp_processor_id()` with optional inversion; `cpu_mt_check()` only validates that `invert` is 0/1.
- Dependencies/integration: no protocol-specific parsing; registers a single `NFPROTO_UNSPEC` match.
- Risks/study notes: semantics depend on runtime packet steering/IRQ affinity, so matching is environmental rather than packet-intrinsic.
