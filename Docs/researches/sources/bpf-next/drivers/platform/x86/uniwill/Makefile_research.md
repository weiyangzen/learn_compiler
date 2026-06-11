# Research: sources/bpf-next/drivers/platform/x86/uniwill/Makefile

Source group: `group-003093-2f61ca75fb9e`
Grouped report: `Docs/researches/groups/group-003093-2f61ca75fb9e_research.md`

## `sources/bpf-next/drivers/platform/x86/uniwill/Makefile`
- Purpose/integration: builds `uniwill-laptop.o` from `uniwill-acpi.o` and `uniwill-wmi.o`.
- Key symbols/deps/risks: the split mirrors the architecture: `uniwill-wmi.c` is the event bridge, `uniwill-acpi.c` is the EC/platform driver and user-facing feature implementation.
