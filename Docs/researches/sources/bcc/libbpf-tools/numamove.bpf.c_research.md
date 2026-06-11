# Research: sources/bcc/libbpf-tools/numamove.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/numamove.bpf.c`
- **Purpose:** Minimal eBPF counter for measuring count and latency of NUMA misplaced page/folio migrations.
- **Important symbols/configuration:** Uses `start` hash keyed by PID/TID low bits to store start timestamps. Global BSS scalars `latency` and `num` are atomically incremented on exit. Four entry probes and four exit probes support both `page` and newer `folio` APIs plus fentry/kprobe fallback.
- **Dependencies/integration/risks:** Integration is intentionally simple so user space can read counters by memory-mapped BSS. Risk points are coarse attribution by 32-bit ID, millisecond truncation in `delta / 1000000U`, and no per-CPU separation, so this is a summary counter rather than a precise histogram.
