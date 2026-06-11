# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/pmc.h

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/pmc.h`
- Purpose: shared PMC definitions for SMU/trace-buffer messaging, metrics layout, CPU IDs, and device state.
- Key symbols/config: register offsets for PMC and FCH, response codes, `struct amd_pmc_dev`, `struct smu_metrics`, and STB-related structs `amd_mp2_dev`/`stb_arg`.
- Dependencies/integration: consumed by `pmc.c`, both STB helper files, and quirks code.
- Risks/study notes: CPU-ID constants drive many switch statements; `struct smu_metrics` layout is ABI-sensitive because firmware writes directly into mapped memory.
