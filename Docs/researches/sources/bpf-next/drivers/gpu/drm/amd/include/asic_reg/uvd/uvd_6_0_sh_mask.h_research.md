# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_sh_mask.h

Source group: `group-001559-e3d633dca0ae`
Grouped report: `Docs/researches/groups/group-001559-e3d633dca0ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_sh_mask.h`
Purpose: bitfield mask/shift definitions for UVD 6.0 registers. It is the field-level companion to `uvd_6_0_d.h`.

Important symbols/configuration:
- Same core domains as the 5.0 mask header: semaphores, VCPU messaging, address config, CGC, LMI, VCPU/RBC, timeouts, PGFSM, power, MIF/JPEG config.
- Adds visible 6.0-specific fielding for `UVD_POWER_STATUS_U__UVD_POWER_STATUS`.
- Includes indexed/internal control fields like `UVD_LMI_VMID_INTERNAL*`, `UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`.
- SUVD/JPEG-related gating/control fields remain present but appear leaner than the 5.0 mask set in this subset.

Dependencies:
- Intended for use with `uvd_6_0_d.h` register offsets and, where applicable, enum values from `uvd_6_0_enum.h`.
- No runtime code; only constants.

Integration role:
- Used wherever the driver assembles 32-bit register values for MMIO/indexed writes or extracts hardware state from reads.
- Critical for ring setup, power transitions, cache management, VMID routing, and clock-gating policy.

Risks:
- Near-duplicate structure with `uvd_5_0_sh_mask.h` makes generation drift or cross-generation copy/paste a real maintenance hazard.
- Large numbers of repeated field groups increase the chance of a caller applying the wrong register’s mask.
- Reserved/opaque fields such as `RFU` are exposed numerically but should not be manipulated casually.

Study notes:
- Best read side-by-side with `uvd_6_0_d.h`: offsets tell you where, masks tell you how.
- Compare repeated address-config and swap-control groups first; they show the recurring hardware programming idioms.
