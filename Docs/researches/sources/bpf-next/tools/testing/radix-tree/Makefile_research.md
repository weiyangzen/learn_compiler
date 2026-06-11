# Research: sources/bpf-next/tools/testing/radix-tree/Makefile

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/radix-tree/Makefile`
- Purpose: userspace build recipe for radix-tree / xarray / maple test binaries.
- Important symbols/configuration: `TARGETS = main idr-test multiorder xarray maple`, `CORE_OFILES`, `OFILES`, generated header prerequisites, and special compilation of kernel library sources like `../../../lib/test_xarray.c`.
- Dependencies: `../shared/shared.mk`, generated headers, shared test support, kernel lib test sources.
- Integration role: assembles mixed userspace/kernellike test executables for data-structure regression and benchmarking.
- Risks: local generated-header dependencies and relative paths are fragile if tree layout changes.
- Study notes: `main` is the broad test driver; `idr-test` is a narrower dedicated executable.
