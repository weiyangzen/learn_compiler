# Research: sources/bpf-next/include/linux/stat.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stat.h`
- Purpose / key symbols / deps: kernel-side stat metadata definitions. Re-exports mode macros, `UTIME_NOW/UTIME_OMIT`, and defines `struct kstat` with rich `statx`-style fields including attributes, timestamps, mount/subvolume IDs, direct-I/O alignment, and atomic write limits.
- Integration / risks / study notes: `kstat` is richer than legacy user ABI structs and carries mask-driven “which fields are valid” semantics. Risks include confusing kernel-internal `result_mask`/attribute bits with user-visible ABI and assuming all advanced fields are always populated.
