# Research: sources/bpf-next/drivers/parport/parport_pc.c

Source group: `group-002944-94c11ed5645f`
Grouped report: `Docs/researches/groups/group-002944-94c11ed5645f_research.md`

## `sources/bpf-next/drivers/parport/parport_pc.c`
- Purpose: main PC-style parallel-port implementation and probe engine, covering ISA, PnP, PCI, platform-created pseudo-devices, Super-I/O discovery, EPP/ECP/FIFO/DMA mode detection, and exported `parport_pc_probe_port()` / `parport_pc_unregister_port()`.
- Important symbols/config: low-level mode helpers `frob_econtrol()`, `change_mode()`, `clear_epp_timeout()`; probing helpers such as `parport_SPP_supported()`, `parport_ECR_present()`, `parport_EPP_supported()`, `parport_ECP_supported()`, `parport_irq_probe()`, and `parport_dma_probe()`. `__parport_pc_probe_port()` is the core constructor, while large `cards[]` and PCI/PnP ID tables encode board-specific BAR layouts and ECR quirks.
- Dependencies/integration: deep integration with the parport core, ISA DMA, PCI, PnP, platform bus, and arch hooks (`parport_pc_find_nonpci_ports`). Other drivers in this subset reuse it directly, notably `parport_cs.c` and `parport_serial.c`.
- Risks/study notes: this code heavily pokes live hardware to infer capabilities, so many paths are heuristic and device-specific. Conditional compilation materially changes behavior (`CONFIG_PARPORT_1284`, `CONFIG_PARPORT_PC_FIFO`, `CONFIG_PCI`, `CONFIG_PNP`, `CONFIG_ISA_DMA_API`), so studying any runtime path requires tracking config guards.
