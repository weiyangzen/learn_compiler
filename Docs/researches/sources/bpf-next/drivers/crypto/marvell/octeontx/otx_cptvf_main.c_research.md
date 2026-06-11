# Research: sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_main.c

Source group: `group-001245-9e893d59c17e`
Grouped report: `Docs/researches/groups/group-001245-9e893d59c17e_research.md`

## `sources/bpf-next/drivers/crypto/marvell/octeontx/otx_cptvf_main.c`
- Purpose: VF PCI driver probe/remove, queue allocation, worker/tasklet setup, IRQ handling, sysfs, and crypto algorithm bring-up.
- Important symbols: `otx_cptvf_probe/remove`, `cptvf_sw_init`, `cptvf_device_init`, misc/done IRQ handlers, sysfs attrs for VF type/group/coalescing.
- Dependencies: VF mailbox, request manager, algorithm layer, register unions from `otx_cpt_hw_types.h`, PCI/MSI-X/DMA APIs.
- Integration role: brings up the actual request-submitting VF, negotiates with PF, allocates circular instruction queues and pending queues, then registers crypto algorithms through `otx_cpt_crypto_init`.
- Risks: remove path only fully tears down after PF ACKs `VF_DOWN`; if PF is unresponsive, resources stay allocated; queue setup and MMIO programming assume one queue slot and fixed chunk semantics.
- Study notes: software completion runs in a tasklet scheduled from the DONE interrupt, not directly in hardirq context.
