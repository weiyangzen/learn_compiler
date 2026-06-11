# Research: sources/bpf-next/arch/powerpc/include/asm/mpic.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mpic.h`
- Purpose: primary PowerPC MPIC interrupt-controller ABI/header. It defines register layouts for standard MPIC and TSI108 variants, controller flags, saved-state structs, and the exported lifecycle/IRQ APIs used by platform interrupt code.
- Important symbols/config: `MPIC_GREG_*`, `MPIC_CPU_*`, `MPIC_IRQ_*` encode register offsets/bitfields; `struct mpic` is the central instance state with DT node, `irq_domain`, `irq_chip`s, register banks, MSI bitmap, PM save state, and feature flags like `MPIC_FSL`, `MPIC_ENABLE_COREINT`, `MPIC_SECONDARY`, `MPIC_REGSET_*`.
- Dependencies/integration: depends on OF/device tree, IRQ core, DCR access, MSI bitmap, SMP/PM/PCI Kconfig branches. This header is the contract between platform setup, IRQ chip implementation, CPU bringup, IPI delivery, and MSI/error-interrupt support.
- Risks/study notes: many fields are conditional on Kconfig, so object layout changes across builds; endianness/DCR/weird-regset handling is central; comments document hardware quirks (FSL/U3/TSI108) that likely drive subtle init/runtime branches in the implementation.
