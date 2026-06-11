# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/Makefile`
Purpose: build many selftest variants for PowerPC copy/memcpy/memmove assembly loops. Important configuration is 64-bit-only compilation, Power4/Altivec flags, generated per-case `SELFTEST_CASE` macros, VMX-specific variants, and special exception-validation binaries using alternate sources/stubs. Integration is tightly coupled to the assembly files and validation C harnesses; risks are substantial ABI sensitivity and dependence on custom local header shims.
