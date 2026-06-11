# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/Makefile

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/Makefile`
Purpose: build manifest for PowerPC ptrace selftests, including TM-only 64-bit binaries. Important config: splits `TM_TESTS`, `TESTS_64`, and generic `TESTS`, adds `-m64` or `-mhtm`, `-fno-pie`, optional `-pthread`, and links shared `harness.c`, `utils.c`, and `lib/reg.S`. Integration role: organizes a broad ptrace regression suite with architecture- and feature-specific flags. Risks/study notes: TM binaries require HTM-capable toolchain/CPU support and a 64-bit build environment.
