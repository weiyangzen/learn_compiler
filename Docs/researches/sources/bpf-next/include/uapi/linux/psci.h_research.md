# Research: sources/bpf-next/include/uapi/linux/psci.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/psci.h`
- Purpose/integration: shared ARM/ARM64/KVM/userspace constants for PSCI firmware call numbers, return codes, and power-state/version encoding helpers.
- Key symbols/deps: mostly macro math: `PSCI_0_2_FN*`, `PSCI_1_*` function IDs, power-state masks/shifts, version decode/build helpers, and `PSCI_RET_*` status codes.
- Risks/study notes: this is protocol/firmware ABI rather than Linux syscall ABI; 32-bit and 64-bit call IDs are distinct and must not be mixed.
