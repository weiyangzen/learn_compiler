# Research: sources/bpf-next/drivers/mmc/host/cavium.h

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/cavium.h`
- Purpose: shared ABI/structure header for Cavium Octeon and ThunderX MMC drivers.
- Important symbols/config: register offset macros for both core and DMA blocks (`MIO_EMM_*`), bitfield masks for command/DMA/status/switch/sample registers, and `CAVIUM_MAX_MMC = 4`. `struct cvm_mmc_host` centralizes shared controller state and host-specific callback hooks; `struct cvm_mmc_slot` stores per-slot cached switch/RCA state and sampling delays.
- Dependencies: Linux core types for clocks, GPIOs, MMIO, MMC, OF, scatterlists, and semaphores. Function prototypes export `cvm_mmc_interrupt()` and per-slot probe/remove helpers.
- Integration role: this header is the contract between `cavium.c` and the SoC frontend files. The `reg_off` / `reg_off_dma` fields let one shared register macro set support different hardware layouts.
- Risks/study notes: many fields have hardware-specific meaning not abstracted away, especially `emm_cfg`, `n_minus_one`, and callback hooks for DMA fixups and shared power. Understanding field semantics requires reading with `cavium.c`, because macros alone do not reveal request flow.
