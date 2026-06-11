# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_1_0_sh_mask.h

Source group: `group-001560-89516873b31e`
Grouped report: `Docs/researches/groups/group-001560-89516873b31e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vce/vce_1_0_sh_mask.h`
Purpose: VCE 1.0 bitfield definitions for the small subset of registers exposed in the paired offset header. Important symbols cover LMI coherency/swap/cache enable, ring buffer base/size/read-write pointers, soft reset bits, busy/status reporting, trap interrupt enable/ack/status, DMA force-on clocks, VCPU cache offsets/sizes, `VCPU_CNTL`, one `CLOCK_GATING_A` bit, and minimal firmware status bits (`BUSY`, `PASS`, `DONE`). Integration role: complements `vce_1_0_d.h`; risks are partial coverage versus the full address map, inconsistent naming style compared with later generations, and semantics hidden behind terse field names like `VCPU_REPORT` or `RD_MC_CID_SWAP`.
