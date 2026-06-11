# Research: sources/bpf-next/tools/testing/selftests/powerpc/primitives/Makefile

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/Makefile`
Purpose: build manifest for the `load_unaligned_zeropad` primitive selftest. Important config: single `TEST_GEN_PROGS`, include path `-I$(CURDIR)`, and dependency on shared `harness.c`. Integration role: packages a userspace build of copied kernel asm/bit-manipulation headers plus the test harness. Risks/study notes: this subtree intentionally vendors trimmed kernel headers, so local include ordering matters.
