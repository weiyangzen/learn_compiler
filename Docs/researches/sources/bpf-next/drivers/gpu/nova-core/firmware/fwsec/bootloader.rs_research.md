# Research: sources/bpf-next/drivers/gpu/nova-core/firmware/fwsec/bootloader.rs

Source group: `group-001849-1ba715252792`
Grouped report: `Docs/researches/groups/group-001849-1ba715252792_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/firmware/fwsec/bootloader.rs`
- Purpose: wraps FWSEC in a small PIO-loaded bootloader path required on Turing/GA100, where the bootloader DMA-loads the actual FWSEC image.
- Important symbols: `BootloaderDesc`, `BootloaderDmemDescV2`, `FwsecFirmwareWithBl`.
- Dependencies: generic Falcon PIO traits, GSP Falcon, firmware request for `"gen_bootloader"`, coherent DMA object creation.
- Integration role: compatibility bridge for platforms where direct FWSEC loading is not used; `run()` resets Falcon, PIO-loads bootloader code + DMEM descriptor, configures FBIF DMA index, then boots.
- Risks: assumes firmware DMA source must mirror target IMEM layout; padding logic compensates but is fragile. Requires FWSEC DMEM destination at offset `0`, otherwise rejects with `EINVAL`.
- Study notes: bootloader itself is loaded into non-secure IMEM below the first 64 KiB ceiling, while DMEM contains the descriptor telling it where the real FWSEC image lives.
