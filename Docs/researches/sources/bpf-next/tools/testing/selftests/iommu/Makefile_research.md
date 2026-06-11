# Research: sources/bpf-next/tools/testing/selftests/iommu/Makefile

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/iommu/Makefile`
- Purpose: build wiring for IOMMU selftest binaries.
- Important symbols/config: adds `-Wall -O2 -Wno-unused-function`, kernel-header include flags via `$(KHDR_INCLUDES)`, links `-lcap`, and declares generated programs `iommufd` and `iommufd_fail_nth`.
- Integration role: standard kselftest makefile registering two compiled executables with `../lib.mk`.
- Dependencies: libcap and exported kernel headers are required at build/link time.
- Risks: no shell wrapper or conditional gating is present here, so environment-specific skip logic must live inside the corresponding binaries.
