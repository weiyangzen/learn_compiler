# Research: sources/bpf-next/arch/s390/pci/pci_insn.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_insn.c`
Wraps s390 PCI instructions (`mpcifc`, `rpcit`, `pcilg`, `pcistg`, `pcistb`, etc.) with retry, exception-table, and logging logic. Key exported APIs are `zpci_mod_fc()`, `zpci_refresh_trans()`, `zpci_set_irq_ctrl()`, `__zpci_load()/zpci_load()`, `__zpci_store()/zpci_store()`, `__zpci_store_block()/zpci_write_block()`, and `zpci_barrier()`; dependencies are s390 facilities, inline asm, MIO static keys, and iomap metadata (`zpci_iomap_start`). Integration-wise this is the arch MMIO/control primitive layer beneath DMA, IRQ, and config access; risks are condition-code/status translation, busy-loop retry behavior, and correct MIO vs FH addressing choice. Study note: uppercase/lowercase log markers distinguish MIO and FH-backed variants.
