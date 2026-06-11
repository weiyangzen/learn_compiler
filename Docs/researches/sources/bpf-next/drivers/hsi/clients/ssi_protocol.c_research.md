# Research: sources/bpf-next/drivers/hsi/clients/ssi_protocol.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/clients/ssi_protocol.c`
- Purpose: implements the McSAAB SSI client protocol on top of HSI and exposes it as a Phonet netdevice. It bridges control/data HSI channels, performs boot/wake handshake, and packetizes Phonet traffic.
- Important symbols: `struct ssi_protocol` holds three state machines (`main_state`, `send_state`, `recv_state`), timers (`tx_wd`, `rx_wd`, `keep_alive`), preallocated command pool, TX queue, and channel IDs resolved by `hsi_get_channel_id_by_name()`. Protocol command encoding is defined by `SSIP_CMD`, `SSIP_BOOTINFO_*`, `SSIP_START_TRANS_CMD`, and state transitions are centralized in `ssip_set_rxstate()` / `ssip_set_txstate()`.
- Dependencies/integration: depends on HSI client APIs (`hsi_async_read/write`, `hsi_start_tx`, `hsi_stop_tx`, `hsi_claim_port`), Phonet/`net_device` APIs, and the controller-side exported wake-test hook `ssi_waketest()`. Exported helper APIs (`ssip_slave_get_master`, `ssip_slave_start_tx`, `ssip_slave_stop_tx`, `ssip_slave_running`, `ssip_reset_event`) let sibling HSI clients coordinate wake/TX ownership with the master protocol instance.
- Risks: heavy dependence on driver-internal invariants via `BUG_ON()` for command pool and SG layout; multiple `FIXME` markers around watchdog timing, padding, and wake-test workaround; endianness handling assumes modem and host match except for explicit Phonet length conversion; reset/error paths mix timers, workqueue, and queued HSI messages, so ordering bugs would be subtle.
- Study notes: `ssip_rxcmd_complete()` is the core command dispatcher; `ssip_pn_xmit()` plus `ssip_xmit()` is the TX pipeline; `ssip_rx_strans()` plus `ssip_rx_data_complete()` is the RX data path. Probe/remove are standard HSI client registration plus netdev setup.
