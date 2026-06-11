# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/mma.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/mma.c`
C harness for the MMA smoke test: seeds two `uint16_t[8]` vectors, expects a 4x4 outer-product matrix in `z`, gates on `PPC_FEATURE2_ARCH_3_1` and `PPC_FEATURE2_MMA`, then calls `test_mma()`. Integration is through `test_harness()` and `utils.h`; risk is narrow coverage, since it validates only one operand pattern and one MMA opcode path.
