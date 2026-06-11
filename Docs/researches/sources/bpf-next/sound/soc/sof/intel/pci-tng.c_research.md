# Research: sources/bpf-next/sound/soc/sof/intel/pci-tng.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-tng.c`
- Purpose: Tangier PCI glue for older Atom-class SOF hardware, including low-level PCI probe, debugfs MMIO map, machine table, chip descriptor, and PCI driver registration.
- Important symbols: `tangier_pci_probe()` maps DSP/optional IMR BARs, enforces 31-bit DMA addressing, registers IRQ handlers, sets `SHIM_IMRX` interrupt mask bits, and initializes `sdev->dsp_box.offset`. `sof_tng_ops` wires Atom-specific run/reset/IRQ/IPC/machine ops. `tng_chip_info` and `tng_desc` describe the platform.
- Dependencies: uses Atom helpers (`atom_run`, `atom_reset`, `atom_send_msg`, `atom_machine_select`, etc.), generic mailbox/block IO from core SOF, register constants from `shim.h`, and generic PCI probe wrapper `sof_pci_probe`.
- Integration role: unlike `pci-tgl.c`, this file contains the platform probe body because Tangier needs special BAR arithmetic and DMA mask handling before generic SOF flows can run.
- Risks: BAR base is adjusted by subtracting `IRAM_OFFSET`; this is hardware-specific and easy to misunderstand. BIOS-supplied IMR base may be absent or bogus (`0x55aa55aa`/`0x0`), so behavior intentionally degrades. IRQ masking defaults to BUSY enabled / DONE disabled, which is important to the IPC protocol.
- Study notes: read `tangier_pci_probe()` alongside `sof_tng_ops`; it shows the minimum platform contract needed before generic IPC and machine registration work.
