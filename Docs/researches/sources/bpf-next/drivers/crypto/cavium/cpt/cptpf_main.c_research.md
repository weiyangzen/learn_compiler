# Research: sources/bpf-next/drivers/crypto/cavium/cpt/cptpf_main.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/cpt/cptpf_main.c`
- Purpose: PF PCI driver, hardware bring-up, firmware loading, group/core assignment, SR-IOV enablement, and PF interrupt setup.
- Important symbols/config: `cpt_disable_cores`, `cpt_enable_cores`, `cpt_configure_group`, firmware path loader `cpt_ucode_load_fw`, `do_cpt_init`, `cpt_device_init`, `cpt_register_interrupts`, `cpt_sriov_init`, and the PCI `probe/remove/shutdown`.
- Dependencies/integration/risk: depends on CSR unions/macros from shared headers and Linux firmware/DMA/PCI APIs. Risks visible in this file: `cpt_device_init()` return is ignored in `probe`, `GENMASK(mcode->num_cores, 0)` appears off-by-one for “number of cores”, microcode byte-swapping does both 64-bit and then 16-bit transforms in place, and resource teardown paths do not unload microcode on probe failure after firmware load.
