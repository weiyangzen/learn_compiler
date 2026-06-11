# Research: sources/bpf-next/drivers/net/ethernet/micrel/ks8851_spi.c

Source group: `group-002587-522df5b2a47f`
Grouped report: `Docs/researches/groups/group-002587-522df5b2a47f_research.md`

## `sources/bpf-next/drivers/net/ethernet/micrel/ks8851_spi.c`
- Purpose: SPI backend for KS8851SNL/KS8851 over SPI. It provides SPI register/FIFO transactions, deferred TX batching via a workqueue, and SPI-driver probe/remove before delegating device management to the common layer.
- Important symbols/configuration: `struct ks8851_net_spi` adds a mutex, TX work item, SPI device pointer, and prebuilt `spi_message` / `spi_transfer` objects. SPI opcodes are `KS_SPIOP_RD`, `KS_SPIOP_WR`, `KS_SPIOP_RXFIFO`, `KS_SPIOP_TXFIFO`; `MK_OP()` encodes register number plus byte-enable selection into the 16-bit SPI command header.
- Dependencies: Linux SPI core, optional half-duplex controller handling, workqueues, and the common KS8851 layer. The backend fills all bus callbacks and also installs `flush_tx_work`.
- Integration role: `ks8851_probe_spi()` sets `bits_per_word = 8`, wires SPI-specific callbacks, enables a broader interrupt mask including `IRQ_TXI` and `IRQ_SPIBEI`, initializes reusable SPI messages, sets `netdev->irq = spi->irq`, and calls `ks8851_probe_common()`. TX is asynchronous: `ks8851_start_xmit_spi()` enqueues skbs after checking cached `tx_space`; `ks8851_tx_work()` serializes actual FIFO writes and updates `queued_len`/`tx_space` afterward.
- Risks: `ks8851_tx_work()` snapshots `last = skb_queue_empty()` before locking and then loops using queue state; logic is correct but non-obvious because the “last packet gets IRQ” policy depends on dequeue order. Cached `tx_space` and `queued_len` are software flow-control estimates until refreshed from hardware; transient mismatch can stop/wake the queue conservatively. SPI errors are logged but do not immediately force device reset or queue teardown.
- Study notes: read `ks8851_rdreg()` carefully; it contains the main half-duplex/full-duplex SPI split and explains why common code can stay transport-agnostic. The SPI backend is also where batching appears: unlike parallel mode, TX completion is mostly decoupled from the caller through queueing and workqueue execution.
