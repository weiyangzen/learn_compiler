# Research: sources/bpf-next/drivers/platform/x86/amd/Makefile

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/Makefile`
- Purpose: build map for AMD platform drivers.
- Key symbols/config: `CONFIG_AMD_3D_VCACHE -> x3d_vcache.o`, `CONFIG_AMD_WBRF -> wbrf.o`, `CONFIG_AMD_ISP_PLATFORM -> amd_isp4.o`; subdirectories `pmc/`, `hsmp/`, `pmf/`, `hfi/`.
- Dependencies/integration: mirrors the Kconfig split and defines final object names/modules.
- Risks/study notes: useful when tracing which config symbol owns a given object or module name.
