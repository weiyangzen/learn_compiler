# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_3_1_d.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_3_1_d.h`
- Purpose: large register-address map for UVD 3.1 hardware, covering command submission, VCPU communication, memory interface, clock gating, power management, ring buffers, and status/timeout reporting.
- Important symbols/configuration: key groups are semaphore/GPCOM (`mmUVD_SEMA_*`, `mmUVD_GPCOM_*`), memory config (`mmUVD_UDEC_*ADDR_CONFIG`, `ixUVD_MIF_*ADDR_CONFIG`), clock/power (`mmUVD_CGC_*`, `ixUVD_CGC_*`, `mmUVD_PGFSM_*`, `mmUVD_POWER_STATUS`), ring buffer control (`mmUVD_RBC_*`), and VCPU/cache control (`mmUVD_VCPU_*`).
- Dependencies/integration: designed to pair with `uvd_3_1_sh_mask.h`; also exposes both `mm` and `ix` namespaces, so consumer code must know which access path each symbol belongs to.
- Risks: this file is only an address catalog, so any misuse comes from choosing the wrong generation or wrong access path; overlapping functional areas across versions make silent misprogramming plausible if a driver includes the wrong ASIC header.
- Study notes: the register groups sketch the entire UVD bring-up flow: program address configs, manage clocks/power, set up VCPU/cache and ring buffer, then monitor status/interrupts.
