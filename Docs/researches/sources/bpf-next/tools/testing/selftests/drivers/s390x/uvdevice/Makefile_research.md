# Research: sources/bpf-next/tools/testing/selftests/drivers/s390x/uvdevice/Makefile

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/s390x/uvdevice/Makefile`
Purpose: architecture-gated build manifest for the Ultravisor device selftest. Important configuration: on non-`s390x` it defines a no-op target; on `s390x` it builds static-ish test settings with arch include paths and `TEST_GEN_PROGS := test_uvdevice`. Integration role: prevents irrelevant builds on other architectures while wiring in arch-specific UAPI headers. Risks/study notes: compilation depends on `asm/uvdevice.h` and correct `ARCH`.
