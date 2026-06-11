# Research: sources/bcc/libbpf-tools/runqlen.h

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqlen.h`
Purpose: shared ABI/constants for `runqlen`.

Important symbols/configuration:
- `MAX_CPU_NR` is fixed at 128.
- `MAX_SLOTS` is 32 for linear queue-length buckets.
- `struct hist` contains only `slots[MAX_SLOTS]`.

Dependencies:
- Uses BPF-compatible integer types.

Integration role:
- Included by both BPF and userspace sides; defines the mmap’d BSS layout.

Risks:
- `MAX_CPU_NR` is a compile-time scalability limit that userspace enforces.
- No metadata is stored with histograms, so userspace must know whether index `i` is global or per-CPU.

Study notes:
- Simpler than `runqlat.h` because run queue length histograms do not need a `comm` label.
