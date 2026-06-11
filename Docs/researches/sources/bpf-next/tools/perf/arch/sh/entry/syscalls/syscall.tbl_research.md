# Research: sources/bpf-next/tools/perf/arch/sh/entry/syscalls/syscall.tbl

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/sh/entry/syscalls/syscall.tbl`
**Purpose:** SuperH syscall ABI table. **Key symbols/config:** `common`-only format, mixes legacy 16-bit UID/GID entrypoints, time32/time64 transitions, and newer syscalls through `rseq_slice_yield`. **Dependencies/integration:** ABI/build source for syscall numbering and entrypoint mapping. **Risks/study notes:** stable numbering and compatibility placeholders are the important contracts; several reserved slots are preserved verbatim.
