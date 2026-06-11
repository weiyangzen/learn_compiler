# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_isr.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_isr.c`
- Purpose: MSI-X interrupt registration and top-half handling for packet solicit completions, core error/status interrupts, and PF↔VF mailbox events.
- Important symbols/config: `nps_pkt_slc_isr`, `nps_core_int_isr`, the various `clear_*_err_intr` helpers, `nitrox_{register,unregister}_interrupts`, and SR-IOV interrupt registration variants.
- Dependencies/integration/risk: depends on HAL recovery helpers, mailbox handler, and tasklet callbacks from common/request code. Risks: only packet-ring vectors are actually requested despite comments about AQM/ZQM vectors, `nps_core_int_tasklet()` is effectively a stub, and SR-IOV path uses the older `pci_enable_msix_exact` style API with a misspelled exported symbol name (`interupts`).
