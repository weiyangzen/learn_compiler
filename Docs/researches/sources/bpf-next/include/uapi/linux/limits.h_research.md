# Research: sources/bpf-next/include/uapi/linux/limits.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/limits.h`
- Purpose: exports a small set of kernel UAPI path/name/xattr/process-size limits.
- Important symbols: `NR_OPEN`, `NGROUPS_MAX`, `ARG_MAX`, `NAME_MAX`, `PATH_MAX`, `PIPE_BUF`, and xattr size/name/list limits.
- Dependencies/configuration: standalone constants only.
- Integration role: consumed by userspace needing kernel-aligned compile-time limits without libc-specific wrappers.
- Risks: these are UAPI constants, not universal runtime truths for all filesystems or libc environments; code should not over-assume portability from them alone.
- Study notes: simple header; main relevance is when auditing hard-coded buffer sizing or syscall argument expectations.
