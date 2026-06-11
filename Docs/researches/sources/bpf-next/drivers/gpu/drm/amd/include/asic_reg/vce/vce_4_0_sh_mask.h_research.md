# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_sh_mask.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_sh_mask.h`
Purpose: full VCE 4.0 bitfield map, covering status, VCPU control, 9 cache windows, extensive soft-reset domains, ring arbitration, system/UENC clock gating, interrupts, LMI coherency/swap/cache, multi-BAR cache programming, MMSCH VF context/GPCOM mailboxes, and hardware version fields. Important symbols show meaningful architectural growth: `ED_ENABLE`, `ONE_CACHE_SURFACE_EN`, many per-subblock reset bits, `*_CID_TRAN`/`*_CID_URG` fields, `VCPU_FLUSH`, virtualization fields (`VCE_MMSCH_*`), and `VCE_HW_VERSION`. Integration role: primary ABI surface for low-level VCE 4.0 programming; risks are high because many fields are tightly packed, some masks span urgency/transaction classes, and confusing similarly named BAR registers (`64BIT_BAR*` vs `40BIT_BAR*`) could corrupt address setup.
