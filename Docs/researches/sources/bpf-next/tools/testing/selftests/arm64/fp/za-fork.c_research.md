# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/za-fork.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/za-fork.c`
- Purpose: process-control side of the ZA fork inheritance test.
- Important symbols: `fork_test_c()`, `main()`, `EXPECTED_TESTS`.
- Dependencies: asm functions `fork_test()`/`verify_fork()`, nolibc-style environment, `kselftest`, `/proc/sys/abi/sme_default_vector_length` presence check as SME support proxy.
- Integration role: validates that parent and child both retain initialized ZA state across `fork()`.
- Risks/study notes: child inverts conventional success by `exit(1)` on success and `exit(0)` on failure, then parent interprets accordingly; odd but intentional in current logic.
