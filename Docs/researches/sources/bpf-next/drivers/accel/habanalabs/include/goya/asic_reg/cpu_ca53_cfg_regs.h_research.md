# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_regs.h

Source group: `group-001007-e7fbd4886a09`
Grouped report: `Docs/researches/groups/group-001007-e7fbd4886a09_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_regs.h`
- Purpose: auto-generated MMIO addresses for the Goya `CPU_CA53_CFG` block.
- Important symbols: addresses exist for core config, per-core reset vector LSB/MSB, reset control, affinity, disable/configuration registers, GIC configuration, power management, debug ROM/debug modes, power/debug status, memory attributes, and PMU registers.
- Integration role: provides the raw register offsets that pair with `cpu_ca53_cfg_masks.h` to form complete register programming definitions.
- Dependencies: intended to be used with the matching mask header; names mirror the mask groups one-for-one.
- Risks: address constants are bare and untyped, so all meaning comes from the paired mask file; incorrect pairing with another prototype’s masks would silently program the wrong fields.
- Study notes: duplicated `_0`/`_1` reset and PMU registers suggest per-core instances inside one CA53 cluster.
