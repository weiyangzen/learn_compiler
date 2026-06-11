# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_irq.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_irq.c`
- Purpose: GT interrupt dispatch/reset/postinstall logic across generations 5, 6, 8, and 11+, including engine-class routing, GuC/GSC/PXP/RPS handling, and media-GT steering.
- Important symbols: `gen11_gt_irq_handler()`, `gen11_gt_bank_handler()`, `gen11_gt_identity_handler()`, `pick_gt()`, `gen8_gt_irq_handler()`, `gen6_gt_irq_handler()`, `gen5_gt_irq_handler()`, plus corresponding `*_reset()` and `*_postinstall()`.
- Dependencies/integration: sits between raw uncore registers and engine IRQ callbacks; integrates uc/GSC proxy, PXP, RPS, media GT split, and interrupt mask/enable programming.
- Risks/study notes: gen11+ uses identity registers with timeout-based validity polling; media and standalone GSC routing makes `pick_gt()` important; reset/postinstall code must match exact engine presence bits or interrupts can be lost/misrouted.
