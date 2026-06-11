# Research: sources/bpf-next/tools/testing/selftests/arm64/abi/syscall-abi.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/abi/syscall-abi.h`
Purpose: shared constants for SVCR bit meanings used by the syscall ABI tests. Important symbols are `SVCR_ZA_MASK`, `SVCR_SM_MASK`, and their bit shifts. Integration role: keeps the C and assembly halves aligned on SVCR semantics. Study note: intentionally minimal header.
