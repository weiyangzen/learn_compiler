# Research: sources/bpf-next/drivers/mmc/host/cavium-octeon.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/cavium-octeon.c`
- Purpose: Octeon SoC-specific frontend for the shared Cavium MMC engine, providing bus serialization, interrupt registration, power GPIO sharing, and an L2-cache-based DMA corruption workaround.
- Important symbols/config: `CVMX_MIO_BOOT_CTL` supports CN70XX bus switching; `l2c_lock_*` helpers implement the EMMC-17978 workaround by locking the “2nd to last” DMA read cache line; probe toggles flags such as `has_ciu3`, `big_dma_addr`, `use_sg`, `need_irq_handler_lock`.
- Dependencies: `cavium.h` shared host/slot implementation, Octeon platform APIs (`octeon_get_io_clock_rate`, model checks, `octeon_bootbus_sem`), OF child devices for per-slot hosts, GPIO descriptors, and 64-bit MMIO.
- Integration role: `octeon_mmc_probe()` builds a `cvm_mmc_host`, maps core and DMA register windows, clears stale interrupts, requests either one legacy IRQ or multiple CIU3 IRQs, gets optional shared power GPIO, then instantiates child slot devices and delegates slot creation to `cvm_mmc_of_slot_probe()`.
- Risks/study notes: behavior differs materially between legacy Octeon and CIU3-capable `octeon-7890-mmc`, especially IRQ model and SG support. The `octeon_mmc_dmar_fixup()` comment says it protects DMA reads, but the visible condition checks `MMC_WRITE_MULTIPLE_BLOCK`; that mismatch is worth validating against hardware docs or errata. Power is reference-counted across slots through `shared_power_users`.
