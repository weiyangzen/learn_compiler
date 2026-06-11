# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/pio.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/pio.c`
- Purpose: packet I/O path for chips using programmed I/O instead of DMA, including transmit queueing, completion handling, RX extraction, and queue suspend/resume.
- Important symbols: `b43legacy_setup_pioqueue()` allocates queue state; `pio_tx_packet()` pushes firmware TX headers plus payload into device FIFOs; `generate_cookie()/parse_cookie()` encode queue+slot identity into the TX status cookie; `b43legacy_pio_rx()` parses PIO RX/TX-status streams.
- Dependencies/integration: depends on `xmit.c` for firmware TX header generation and RX/TX status parsing, on MMIO helpers in `b43legacy.h`, and on mac80211 SKB/status APIs; `b43legacy_pio_init()` wires four device queues and sets IRQ mask workarounds for older cores.
- Risks: queue accounting (`tx_devq_used`, `tx_devq_packets`) must stay exact; old-core workaround ordering changes TX register writes; cookie decoding assumes valid queue pointers; PIO4 RX path multiplexes TX status rather than frame data.
- Study notes: the key flow is `b43legacy_pio_tx()` -> tasklet -> `pio_tx_packet()` -> firmware status -> `b43legacy_pio_handle_txstatus()`.
