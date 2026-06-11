# Research: sources/bpf-next/drivers/net/fddi/defza.c

Source group: `group-002677-130f9b68627c`
Grouped report: `Docs/researches/groups/group-002677-130f9b68627c_research.md`

## `sources/bpf-next/drivers/net/fddi/defza.c`
- Purpose: DEC FDDIcontroller 700/700-C (`DEFZA`) TURBOchannel driver using an MMIO command/ring model rather than the older PDQ command interface.
- Important symbols/config: top-level tuning knobs `FZA_RING_TX_MODE` and `FZA_RING_RX_SIZE`, module parameter `loopback`, ordered/weak MMIO helpers (`read*_o/u`, `write*_o/u`), and core paths such as `fza_cmd_send`, `fza_reset`, `fza_rx`, `fza_tx`, `fza_start_xmit`, `fza_open`, and `fza_interrupt`.
- Dependencies: TC bus support, FDDI netdevice layer, DMA mapping, wait queues, timers, and `defza.h` for register/ring/command definitions.
- Integration role: `fza_probe` claims TC MMIO space, maps registers, requests IRQ, performs reset/INIT handshake, reads firmware-provided ring addresses and defaults, populates `netdev_ops`, and registers the device; `fza_remove` unwinds that state.
- Runtime structure: commands are posted through firmware-owned command rings (`INIT`, `MODCAM`, `PARAM`, `MODPROM`); RX uses host DMA buffers and per-packet replacement; TX writes into on-card packet memory and descriptor rings; interrupts drive command completion, TX/RX service, unsolicited events, link changes, and automatic reset/reinit on HALT.
- Risks: `fza_cmd_send` masks `FZA_MASK_STATE_CHG` and returns `NULL` on a full command ring without restoring the old interrupt mask, which can strand state-change interrupts; `fza_start_xmit` frees the skb even when returning a nonzero value, but a non-`NETDEV_TX_OK` return conventionally means the driver kept ownership; `fza_open` allocates RX buffers before INIT/PARAM and visible error exits do not free them, so open-failure leaks are plausible; `rtoken_timeout` is explicitly converted to milliseconds to match buggy firmware, so parameter semantics are hardware-specific.
- Study notes: follow the hardware state machine in `fza_interrupt` first, then read `fza_cmd_send` plus the RX/TX ring handlers; this driver is easier to understand as a firmware-driven finite-state machine than as a conventional NIC.
