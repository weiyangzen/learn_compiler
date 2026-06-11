# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/Makefile

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/Makefile`
- Purpose: build map for the AMD PMC driver.
- Key symbols/config: `amd-pmc.o` is composed of `pmc.o`, `pmc-quirks.o`, `mp1_stb.o`, and optionally `mp2_stb.o`.
- Dependencies/integration: shows MP1 STB is core to PMC while MP2 STB is conditional.
- Risks/study notes: useful for locating suspend logic vs trace-buffer helpers.
