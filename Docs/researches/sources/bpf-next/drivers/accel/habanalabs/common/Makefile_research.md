# Research: sources/bpf-next/drivers/accel/habanalabs/common/Makefile

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/Makefile`
- Purpose: lists common HabanaLabs source files and includes MMU/PCI sub-makefiles.
- Key symbols/config: `HL_COMMON_FILES` includes driver/device/context/memory/CS/security/state-dump code; `common/hldio.o` is conditional on `CONFIG_HL_HLDIO`.
- Dependencies/integration: feeds the parent Makefile’s `habanalabs-y`.
- Risks/study notes: CB, MMU, and submission code are all in “common”, so hardware specializations likely layer atop these interfaces.
