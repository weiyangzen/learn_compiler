# Research: sources/bpf-next/tools/testing/selftests/fchmodat2/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/fchmodat2/Makefile`
Purpose: build recipe for the `fchmodat2` selftest.

Important symbols/configuration: `CFLAGS` enables warnings, debug info, AddressSanitizer, UBSan, and kernel headers via `$(KHDR_INCLUDES)`. GCC-only `-static-libasan` is added when `LLVM` is unset. `TEST_GEN_PROGS := fchmodat2_test`.

Dependencies/integration: includes `../lib.mk`, so it plugs into kselftest’s standard build/run framework. Sanitizers indicate this test is intended to catch userland misuse too, not only kernel failures.

Risks/study notes: sanitizer/static-link behavior differs by compiler, explicitly handled here. Useful as a small example of compiler-conditional sanitizer setup in selftests.
