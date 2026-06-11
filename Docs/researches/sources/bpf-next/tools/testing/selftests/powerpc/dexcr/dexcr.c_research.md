# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr.c`
Purpose: shared low-level DEXCR helpers for presence detection, prctl wrappers, hash instruction helpers, and child-process waiting. Important symbols are `dexcr_exists()`, `pr_get_dexcr()`, `pr_set_dexcr()`, `hashst()`, `hashchk()`, `do_bad_hashchk()`, and `get_dexcr()` reading DEXCR/HDEXCR SPRs. Integration spans all DEXCR binaries; risks are architecture-specific signal/probe behavior and direct inline-assembly use of privileged-looking facilities exposed via userspace-visible SPRs.
