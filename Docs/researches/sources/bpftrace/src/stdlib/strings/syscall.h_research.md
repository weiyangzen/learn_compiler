# Research: sources/bpftrace/src/stdlib/strings/syscall.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/strings/syscall.h`
Purpose: architecture-specific syscall-number-to-name tables for BPF-side lookup. Important symbols: `syscall_str`, `syscall_names[]`, `unknown_syscall`, and preprocessor selection on `__TARGET_ARCH_*`. Dependencies: `"strings.h"`, `<linux/types.h>`, and architecture macro definitions supplied during compile. Integration role: backs `__syscall_name` so bpftrace can stringify syscall IDs inside BPF across supported arches. Risks/study notes: large generated/static data, sparse numbering, and arch divergence are central; unsupported architectures intentionally fall back to an almost-empty table.
