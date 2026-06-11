# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_denormal.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/fpu_denormal.c`
Purpose: verify a specific floating-point denormal-to-double conversion path on POWER8-class behavior. The test crafts a denormal `float`, converts it to `double`, and checks the exact bit pattern. Integration is tiny but hardware-sensitive; the main study note is that the failure mode discussed is kernel-side FP save/restore crashiness, so the test is intentionally narrow.
