# Research: sources/bpf-next/drivers/mtd/devices/spear_smi.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/spear_smi.c`
- Purpose: Serial NOR MTD driver for the SPEAr SMI controller, replacing SPI transfers with controller-specific register/interrupt/DMA-less operations.
- Important symbols: `struct spear_smi` models controller state, IRQ completion, attached flash slots, and clock; `flash_devices[]` is the JEDEC-like chip table with erase opcode/page/sector geometry; `spear_smi_read_sr()/wait_till_ready()/write_enable()` implement controller-mediated command flow; `spear_mtd_read/write/erase()` provide banked MTD ops; `spear_smi_probe_flash()` issues `RDID` to discover each banked device.
- Dependencies: platform bus, IRQs, clock framework, DT or platform data (`spear_smi_plat_data`), MTD partitions.
- Integration role: Controller-specific glue that can expose multiple NOR chips connected to different SMI banks as separate MTD devices.
- Risks/study notes: correctness depends on interrupt-driven command completion and controller mode switching between HW/SW/write-burst modes; DT parsing logic writes repeated children into `board_flash_info` and deserves close review because the snippet shows a single allocation but bank-indexed later access; write path carefully forces byte-only MMIO writes when size/alignment would violate WB mode constraints.
