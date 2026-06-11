# Research: sources/bpf-next/drivers/mmc/host/cavium-thunderx.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/cavium-thunderx.c`
- Purpose: ThunderX PCI frontend for the same shared Cavium MMC core, replacing OF-platform/Octeon specifics with PCI resource management and MSI-X interrupt setup.
- Important symbols/config: `thunder_mmc_register_interrupts()` allocates 1..9 MSI-X vectors and binds each to `cvm_mmc_interrupt`; probe sets `reg_off = 0x2000` and `reg_off_dma = 0x160`, reflecting ThunderX register layout differences from Octeon.
- Dependencies: PCI core (`pcim_*`, MSI-X APIs), clock API, OF child nodes for slot subdevices, DMA mask configuration, and `cavium.h`/`cavium.c` shared request logic.
- Integration role: `thunder_mmc_probe()` enables the PCI device, maps BAR0, enables the controller clock, initializes `cvm_mmc_host` callbacks/flags, clears bootloader interrupt state and DMA FIFO, registers interrupts, then creates per-slot child devices and calls `cvm_mmc_of_slot_probe()`.
- Risks/study notes: resource setup is concise because most logic lives in `cavium.c`; understanding behavior requires reading both files together. Error cleanup carefully destroys dummy slot platform devices and disables the clock. The driver assumes 48-bit DMA addressing and scatter-gather support.
