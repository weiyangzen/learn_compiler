# Research: sources/bpf-next/tools/testing/selftests/mm/write_to_hugetlbfs.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/write_to_hugetlbfs.c`
- Purpose: helper binary that allocates hugetlb memory through three mechanisms (`hugetlbfs` file, anonymous `MAP_HUGETLB`, SysV SHM) with optional populate/write/sleep/private/noreserve variations.
- Important symbols/config: `enum method` selects backend; `sig_handler()` cleans up SysV SHM on `SIGINT`; CLI flags `-p`, `-s`, `-m`, `-o`, `-w`, `-l`, `-r`, `-n` map directly to test dimensions; `main()` performs allocation and optional write/hold behavior.
- Dependencies/integration: used by the wrapper shell script and likely hugetlb reservation/charging tests outside this prompt; depends on `mmap`, `shmget/shmat/shmdt`, hugetlbfs paths, and MAP/SHM hugetlb flags.
- Risks/study notes: only the SHM path has explicit signal-time cleanup; HUGETLBFS mode leaves file lifecycle to the caller; method selection is strict and exits on invalid inputs.
