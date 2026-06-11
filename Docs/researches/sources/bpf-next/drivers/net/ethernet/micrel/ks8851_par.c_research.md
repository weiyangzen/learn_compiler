# Research: sources/bpf-next/drivers/net/ethernet/micrel/ks8851_par.c

Source group: `group-002587-522df5b2a47f`
Grouped report: `Docs/researches/groups/group-002587-522df5b2a47f_research.md`

## `sources/bpf-next/drivers/net/ethernet/micrel/ks8851_par.c`
- Purpose: parallel-bus backend for KS8851-16MLL. It implements MMIO register/FIFO access, transmit path, endian-strap validation, and platform-driver probe/remove, then hands control to the common layer.
- Important symbols/configuration: `struct ks8851_net_par` extends `struct ks8851_net` with MMIO pointers, a spinlock, and `cmd_reg_cache`. Byte-enable bits `BE3..BE0` are used to compose command-register writes. `ks_check_endian()` is notable: it detects incorrect hardware endian strapping by deliberately reading `KS_CIDER` through an address pattern whose byte-enable meaning flips under swapped endianness.
- Dependencies: platform resources with two MMIO regions, polling helper `readx_poll_timeout_atomic()`, and the common KS8851 layer via callback assignments (`rdreg16`, `wrreg16`, `rdfifo`, `wrfifo`, `start_xmit`).
- Integration role: `ks8851_probe_par()` allocates the netdev, installs the parallel-specific callbacks, sets a reduced interrupt mask (`IRQ_LCI | IRQ_RXI | IRQ_RXPSI`), maps data and command windows, validates endianness, captures IRQ, and calls `ks8851_probe_common()`. TX is synchronous in `ks8851_start_xmit_par()`: write FIFO, trigger `TXQCR_METFE`, poll for completion, then free the skb immediately.
- Risks: the parallel TX path busy-waits up to 1 second in atomic polling, which can be expensive under fault conditions. `ks8851_rdfifo_par()` uses `ioread16_rep()` into `(u16 *)buff + 1`, relying on the common RX path’s deliberate headroom/status layout; this is subtle ABI coupling. Interrupt mask omits `IRQ_TXI`, so TX completion is purely polled here.
- Study notes: this file is the clearest view of the KS8851 parallel command protocol: register access is encoded via byte-enable bits in a separate command window, while FIFO reads/writes go through the data window. Compare its immediate TX strategy with the queued work model in the SPI backend.
