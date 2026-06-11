# Research: sources/bpf-next/tools/testing/selftests/exec/load_address.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/load_address.c`
Purpose: selftest for executable load placement. It introspects the current program via `dl_iterate_phdr()` and checks whether the runtime load address respects ELF `PT_LOAD` alignment and whether `PT_INTERP` presence matches static-vs-dynamic expectations.

Important symbols/configuration: `struct Statistics`, `ExtractStatistics()`, `ksft_set_plan(4)`, `interp_needed = strstr(argv[0], ".static.") == NULL`. It also dumps `/proc/self/maps` for debugging context before validating alignment, power-of-two alignment, and effective load-address alignment.

Dependencies/integration: glibc dynamic loader APIs from `<link.h>`, ELF program header constants, and `kselftest.h`. It is a pure userspace probe used to validate kernel/loader behavior seen by exec selftests.

Risks/study notes: executable selection is encoded indirectly via filename substring `.static.`; that is brittle but intentional for test matrix naming. `dl_iterate_phdr()` assumes the main executable has empty `dlpi_name`, which is typical but platform/libc dependent. Good study target for how ELF phdrs surface into runtime loader metadata.
