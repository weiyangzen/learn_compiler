# Research: sources/bpf-next/init/version.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/init/version.c`
- Purpose: wraps version/build identity exports and early hostname parsing.
- Important symbols: `early_hostname()` updates `init_uts_ns.name.nodename`, `linux_proc_banner[]`, `BUILD_SALT`, `BUILD_LTO_INFO`, weak declarations for `init_uts_ns` and `linux_banner`, then `#include "version-timestamp.c"` to override them.
- Integration: exports `init_uts_ns` and binds generated build metadata into the init subsystem.
- Risks/study notes: the weak-then-include pattern is build-system-sensitive and intentionally unusual; the comment explains it is required because version/timestamp finalize very late.
