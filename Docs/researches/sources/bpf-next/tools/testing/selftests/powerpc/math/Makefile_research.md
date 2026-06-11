# Research: sources/bpf-next/tools/testing/selftests/powerpc/math/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/math/Makefile`
Purpose: build floating-point, VMX, VSX, and MMA state-preservation tests. Important configuration is common `-pthread -m64 -maltivec`, per-target extra sources, VSX flagging for `vsx_preempt`, and inclusion of `mma.S`. Integration is a compact math/state sub-suite under the common harness.
