# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/Makefile

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/Makefile`
- Purpose: build layout for HSMP shared code, hwmon extension, and the two transport frontends.
- Key symbols/config: `hsmp_common.o` from `hsmp.o` plus optional `hwmon.o`; `AMD_HSMP_PLAT -> amd_hsmp.o` from `plat.o`; `AMD_HSMP_ACPI -> hsmp_acpi.o` from `acpi.o`.
- Dependencies/integration: common mailbox/miscdevice layer is always shared when either transport selects `AMD_HSMP`.
- Risks/study notes: object split makes `hsmp.h`/`hsmp.c` the central ABI for the frontend files.
