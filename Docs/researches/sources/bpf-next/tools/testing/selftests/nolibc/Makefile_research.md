# Research: sources/bpf-next/tools/testing/selftests/nolibc/Makefile

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/nolibc/Makefile`
- Purpose: build rules for nolibc selftests, producing both a pure nolibc static binary and a libc-linked comparison binary.
- Important symbols/config: `TEST_GEN_PROGS := nolibc-test libc-test`, nolibc-specific `CFLAGS`, conditional `LDLIBS = -lgcc`, inclusion of `../lib.mk`, `Makefile.compiler`, `Makefile.include`.
- Dependencies/integration: relies on shared selftest build framework plus a `headers` prerequisite for nolibc headers.
- Risks/study notes: nolibc binary is explicitly `-nostdlib -nostdinc -static`, so portability depends on toolchain support and the `tools/include/nolibc` headers.
