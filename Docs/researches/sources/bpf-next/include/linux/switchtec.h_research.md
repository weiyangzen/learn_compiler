# Research: sources/bpf-next/include/linux/switchtec.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/switchtec.h`
- Purpose: hardware register and device-structure header for the Microsemi Switchtec PCIe switch driver, covering MRPC, event, flash, NTB, partition, and PFF CSR MMIO layouts.
- Important symbols/config: many packed register structs (`mrpc_regs`, `sw_event_regs`, `sys_info_regs*`, `flash_info_regs*`, `ntb_*`, `pff_csr_regs`), generation enums/constants, event bits, and the main `switchtec_dev` object with MMIO mappings, work items, queues, DMA MRPC buffer, and notifier hooks.
- Dependencies/integration: depends on PCI, cdev, workqueues, waitqueues, DMA. This header is effectively the driver’s hardware ABI map and central shared state definition across Switchtec driver components.
- Risks/study notes: packed MMIO struct layout is ABI-critical; any mismatch with hardware docs/firmware revisions would corrupt accesses. `switchtec_dev` comments show locking requirements around MRPC state; study those before touching queue/alive/state fields.
