# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/Makefile

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/Makefile`
- Purpose: build map for PMF core and feature submodules.
- Key symbols/config: `amd-pmf.o` aggregates `core.o`, `acpi.o`, `sps.o`, `auto-mode.o`, `cnqf.o`, `tee-if.o`, and `spc.o`.
- Dependencies/integration: shows PMF is a multi-feature monolith with ACPI, policy, and TEE pieces linked together.
- Risks/study notes: absent files here (`sps.o`, `tee-if.o`) are important for full behavior but not visible in this work item.
