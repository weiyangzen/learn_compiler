# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_axuser_nonsecured_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_axuser_nonsecured_regs.h`
Purpose: address map for non-secured AXUSER-related knobs of the rotator-0 QM.

Important symbols/configuration: registers configure HB attributes such as `ASID`, MMU bypass, strong ordering, no-snoop, write reduction, atomic-read behavior, QoS, core/e2e coordination, explicit read/write override low/high words, plus LB-side coordinate/lock/reserved/override registers.

Dependencies: complements `rot0_qm_regs.h` and the AXI/cache/prot fields in `rot0_masks.h`; this block is specifically about AXUSER sideband semantics rather than queue state.

Integration role: gives software a dedicated place to shape MMU, snoop, QoS, and ordering metadata for QM-generated AXI traffic in non-secured mode.

Risks: these bits affect memory ordering, coherence, and translation behavior. Misuse can cause performance regressions at best and data visibility/security issues at worst. Because there are override registers, accidental “force” configuration is a realistic hazard.

Study notes: the split between `HB_*` and `LB_*` suggests different sideband schemas for high-bandwidth and local-bus paths. The presence of `ASID` and `MMU_BP` is a strong hint this block participates in address-space tagging.
