# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptpf.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptpf.h`
- Purpose: PF-side device model and microcode bookkeeping.
- Important symbols/config: core/group limits (`CPT_MAX_*`), `struct microcode`, `struct cpt_vf_info`, `struct cpt_device`, and `cpt_mbox_intr_handler()` prototype.
- Integration/study notes: `struct cpt_device` is the PF hub for PCI BAR access, VF state, and loaded microcode groups; `next_mc_idx` and `next_group` are key to understanding later PF init logic.
