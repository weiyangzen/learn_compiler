# Research: sources/bpf-next/arch/arm64/include/asm/vncr_mapping.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vncr_mapping.h`
Purpose: constant byte offsets for system registers stored in a VNCR page.

Important symbols/configuration: large list of `VNCR_*` offsets spanning EL2/EL1 timer, trap, GIC, PMU, MPAM, and debug-related state.

Dependencies/integration: consumed by virtualization/KVM code that treats VNCR as a packed register page.

Risks/study notes: this is binary-layout ABI inside virtualization code. Offsets are byte displacements and must match architectural expectations exactly.
