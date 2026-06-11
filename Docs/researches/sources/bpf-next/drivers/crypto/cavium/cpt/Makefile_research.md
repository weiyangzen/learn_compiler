# Research: sources/bpf-next/drivers/crypto/cavium/cpt/Makefile

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/Makefile`
- Purpose: build composition for CPT PF and VF drivers.
- Important symbols/config: `obj-$(CONFIG_CAVIUM_CPT) += cptpf.o cptvf.o`; PF object aggregates `cptpf_main.o cptpf_mbox.o`, VF aggregates `cptvf_main.o cptvf_reqmanager.o cptvf_mbox.o cptvf_algs.o`.
- Integration/study notes: the split maps directly to SR-IOV PF/VF roles; mailbox and request-manager code are separate compilation units on both sides.
