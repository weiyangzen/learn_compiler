# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/Makefile`
Purpose: build DEXCR tests plus helper utilities `lsdexcr` and `chdexcr`. Important configuration is `CFLAGS += $(KHDR_INCLUDES)` and non-PIE/no-ROP-protect flags for `hashchk_test`, which likely matter for low-level instruction and signal behavior. Integration uses common harness/utils plus shared `dexcr.c`.
