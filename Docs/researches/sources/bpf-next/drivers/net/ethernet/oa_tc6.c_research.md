# Research: sources/bpf-next/drivers/net/ethernet/oa_tc6.c

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oa_tc6.c`
- Purpose: reusable OPEN Alliance TC6 MAC-PHY-over-SPI library implementing register access, MDIO emulation, data chunk framing/deframing, background SPI pumping, and a thin exported API for MAC-PHY based drivers.
- Important symbols/configuration: `struct oa_tc6` owns SPI buffers, internal PHY/mdiobus objects, one-slot TX staging (`ongoing_tx_skb`/`waiting_tx_skb`), RX reassembly skb, kthread, credits/chunk counters, and IRQ wakeup state. Constants encode TC6 control/data headers, chunk sizes (`64` byte payloads), max register burst (`128`), and max buffered TX chunks (`48`).
- Data/control flow: `oa_tc6_read/write_register[s]()` serialize control SPI transfers under `spi_ctrl_lock`; `oa_tc6_init()` resets the MAC-PHY, unmasks error interrupts, registers an MDIO bus, connects the internal PHY, enables config sync, seeds credits from `BUFFER_STATUS`, then starts a realtime SPI kthread plus IRQ. Runtime TX uses `oa_tc6_start_xmit()` to enqueue a single waiting skb; the SPI thread converts skb data into TC6 chunks and simultaneously drains RX chunks.
- PHY/deps: depends on SPI core, phylib, mdiobus, `FIELD_PREP/GET`, `readx_poll_timeout`, and the public ABI in `<linux/oa_tc6.h>`. It supports direct Clause 22 and selected Clause 45 MMD access via TC6 memory-map selectors.
- Risks: only one queued skb is supported; backpressure is implemented by stopping the netdev queue when `waiting_tx_skb` is occupied. RX reassembly assumes well-formed chunk ordering and treats several conditions (`HEADER_ERROR`, loss-of-frame, config unsync, bad RX header) as fatal/non-recoverable. `oa_tc6_mdiobus_read()` stores the result of `oa_tc6_read_register()` in a `bool ret`, which truncates negative error codes to `1`.
- Study notes: the key logic is in `oa_tc6_try_spi_transfer()`, `oa_tc6_process_spi_data_rx_buf()`, and `oa_tc6_prcs_rx_chunk_payload()`. This file is a framework, not a PCI/platform driver: integration happens through exported symbols like `oa_tc6_init()`, `oa_tc6_exit()`, `oa_tc6_start_xmit()`, and register helpers.
