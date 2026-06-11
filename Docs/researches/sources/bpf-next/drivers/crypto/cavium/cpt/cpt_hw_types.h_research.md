# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cpt_hw_types.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cpt_hw_types.h`
- Purpose: register/descriptor ABI definitions for Thunder CPT instructions, results, and control/status CSRs.
- Important symbols/config: `union cpt_inst_s`, `union cpt_res_s`, and many union overlays for PF/VF queue registers (`cptx_pf_qx_ctl`, `cptx_vqx_*`). All use endian-conditional bitfields to match hardware word layout.
- Dependencies/integration/risk: consumed by both PF and VF code to program queues and parse completions. Main risk is bitfield ABI fragility: correctness depends on compiler/kernel bitfield conventions and the `__BIG_ENDIAN_BITFIELD` selection matching actual instruction/result memory format.
