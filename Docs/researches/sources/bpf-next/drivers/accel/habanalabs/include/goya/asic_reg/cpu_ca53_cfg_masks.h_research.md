# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_masks.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_masks.h`
- Purpose: auto-generated bitfield metadata for the Goya `CPU_CA53_CFG` register block.
- Important symbols: shift/mask pairs cover ARM execution mode/config (`AA64NAA32`, endianness, Thumb, VINITHI), reset vector low/high words, reset control, affinity, feature disable knobs, GIC peripheral base/IRQ config, power management, debug ROM base, debug mode enables, power/debug status, memory attributes, and PMU event inputs.
- Integration role: this is the companion to the `*_regs.h` address file; software writes/read-modify-writes raw MMIO registers using these masks instead of hard-coded literals.
- Dependencies: relies on matching `mmCPU_CA53_CFG_*` addresses from the register header.
- Risks: several fields are multi-bit per-core signals packed into a single register, so callers must apply shifts carefully; these macros are chip-generation-specific and should not be mixed with Gaudi/Gaudi2 definitions.
- Study notes: the block exposes full low-level CPU bring-up and debug control, so this header is relevant for boot, power-state inspection, and secure/debug gating analysis.
