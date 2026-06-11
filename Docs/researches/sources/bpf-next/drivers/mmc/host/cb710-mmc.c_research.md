# Research: sources/bpf-next/drivers/mmc/host/cb710-mmc.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/cb710-mmc.c`
- Purpose: MMC/SD function driver for the ENE CB710 card reader, using PIO transfers, synchronous polling for command/data completion, and a minimal interrupt path mainly for card insertion events.
- Important symbols/config: `cb710_clock_divider_log2[]` and `cb710_src_freq_mhz[]` derive effective SD clock from PCI config space; `struct cb710_mmc_reader` (from header) holds request state and a finish work item; `CB710_MMC_REQ_TIMEOUT_MS` documents the fixed ~2s busy timeout.
- Dependencies: CB710 core helpers from `linux/cb710.h` and local header MMIO constants, PCI config access, MMC core, SG iterators, workqueues, and platform-driver glue layered over a CB710 slot object.
- Integration role: `cb710_mmc_init()` allocates the `mmc_host`, installs a slot IRQ callback via `cb710_set_irq_handler()`, sets host caps/clock limits, then registers with MMC core. Actual MMC requests are processed synchronously by `cb710_mmc_request()` calling `cb710_mmc_command()` (and optional stop), then completion is deferred to `finish_req_bh_work`.
- Transfer behavior: only PIO is implemented. Reads use a documented “FIFO read hack” to discard two dwords and clear an underflow bit before normal transfers. Block-size support is restricted: non-16-byte-aligned sizes are only accepted for a single 8-byte block.
- Risks/study notes: many comments call out reverse-engineered or “magic” behavior, including power-up sequencing and unclear register semantics. Timeouts are busy-loop based rather than interrupt/timer driven. Error handling collapses most hardware issues into `-EIO`, so deeper diagnostics require register dumps and status-bit study.
