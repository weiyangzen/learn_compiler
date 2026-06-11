# Research: sources/bpf-next/drivers/infiniband/hw/irdma/irdma.h

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/irdma.h`
- Purpose: common hardware-facing definitions shared across generations: register-index enums, masks/shifts enum ordering, capability structs, multicast context structs, and generation init prototypes.
- Important symbols: `enum irdma_registers`, `enum irdma_shifts`, `enum irdma_masks` are the index contracts used by per-generation register/mask arrays; `struct irdma_uk_attrs` and `struct irdma_hw_attrs` hold negotiated hardware capabilities.
- Dependencies: consumed by all generation-specific hardware files and generic code in `hw.c`.
- Integration role: this is the cross-generation ABI layer inside the driver, allowing generic code to use indexed tables instead of hardcoding per-device registers.
- Risks/study notes: array order must stay synchronized with all per-generation `*_regs`, `*_masks`, and `*_shifts` initializers. `enum irdma_vers` drives many feature/branch decisions across bring-up and teardown.
