# Research: sources/bpf-next/drivers/mmc/host/cavium.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/cavium.c`
- Purpose: shared implementation for Cavium Octeon/ThunderX MMC controllers: command encoding, bus/slot switching, PIO buffer transfers, external DMA setup, interrupt completion, DT slot parsing, and MMC core integration.
- Important symbols/config: `cvm_mmc_cr_types[]` plus `cvm_mmc_get_cr_mods()` translate Linux MMC command/response semantics to hardware XOR overrides; `struct cvm_mmc_host`/`cvm_mmc_slot` are defined in the header but used heavily here. Key register programming flows are `MIO_EMM_SWITCH`, `MIO_EMM_CMD`, `MIO_EMM_DMA*`, `MIO_EMM_RSP_STS`.
- Dependencies: MMC core, SG iterators, DMA mapping, regulators/GPIO-based CD/WP, 64-bit MMIO field packing via `FIELD_PREP/FIELD_GET`, and host-specific callbacks supplied by Octeon/ThunderX frontends.
- Integration role: `cvm_mmc_request()` is the MMC entry point; it serializes bus access, switches to the target slot, then either uses `cvm_mmc_dma_request()` for multi-block read/write commands or programs a direct command/PIO buffer path. `cvm_mmc_interrupt()` is the shared completion handler that checks status, finishes DMA, copies read buffers, sets responses, and invokes the request completion callback.
- Data path behavior: non-DMA writes copy payload into an internal buffer register window before issuing the command; non-DMA reads map SG and copy back on `BUF_DONE`. DMA path supports either a single descriptor (`prepare_dma_single`) or FIFO-fed scatter-gather queue (`prepare_dma_sg`) depending on `host->use_sg`.
- Risks/study notes: the driver keeps only one active request across all slots and uses host-provided serialization primitives, so cross-slot sequencing is essential. Multi-block operations are special-cased to DMA only when a STOP command is present. Slot switch state is cached in `cached_switch`/`cached_rca`; incorrect cache invalidation would break multi-slot behavior.
