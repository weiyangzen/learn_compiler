# Research: sources/bpf-next/drivers/net/ethernet/asix/ax88796c_main.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_main.c`
- Purpose: main AX88796C SPI Ethernet driver: probe/remove, open/close, TX/RX, interrupt handling, PHY link tracking, and deferred work.
- Important symbols: module defaults `comp`, `msg_enable`, `no_regs_list`; worker/event bits `EVENT_INTR`, `EVENT_TX`, `EVENT_SET_MULTI`; `ax88796c_probe()`, `ax88796c_open()`, `ax88796c_work()`, `ax88796c_start_xmit()`, `ax88796c_receive()`, `ax88796c_handle_link_change()`.
- Dependencies: SPI transport helpers, register/descriptor ABI from `ax88796c_main.h`, generic PHY/MDIO/netdev APIs, device-tree MAC address helpers, and workqueue/per-CPU stats infrastructure.
- Integration role: builds the `net_device`, registers an internal MDIO bus, connects to the PHY, serializes chip access with `spi_lock`, prepends/removes AX88796C-specific TX/RX framing, and uses a workqueue to process IRQ/TX/multicast events outside hard IRQ context.
- Risks: `ax88796c_set_mac()` sets `MACCR_SPEED_100` in the full-duplex branch instead of `MACCR_DUPLEX_FULL`, which looks like a real programming bug; `ax88796c_set_features()` calls `ax88796c_set_csums()` without taking `spi_lock` even though `ax88796c_set_csums()` asserts that the lock is held; `IMR_DEFAULT` only enables `TXERR`, but the worker/ISR logic handles RX/link/TX-page events too, so interrupt-mask intent should be verified.
- Study notes: probe ignores the return values of `ax88796c_hard_reset()` and `ax88796c_reload_eeprom()`; TX framing uses chip-specific SOP/SEG/EOP headers and optional compressed SPI command width; multicast filtering is hash-based and programmed into `P3_MFAR*`.
