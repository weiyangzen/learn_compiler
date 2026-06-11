# Research: sources/bpf-next/tools/testing/selftests/fpu/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/fpu/Makefile`
Purpose: build/install rules for FPU selftests.

Important symbols/configuration: links math library `-lm`; builds `test_fpu`; installs `run_test_fpu.sh`.

Dependencies: `../lib.mk`.

Integration role: pairs a simple userspace test binary with a root-only module-loading runner.

Risks: runtime requires the `test_fpu` kernel module and debugfs exposure.

Study notes: build side is minimal; almost all complexity is runtime setup.
