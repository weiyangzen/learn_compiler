# Research: sources/bpf-next/drivers/tty/n_gsm.c

Source group: `group-003375-e9bd835b757b`
Grouped report: `Docs/researches/groups/group-003375-e9bd835b757b_research.md`

## `sources/bpf-next/drivers/tty/n_gsm.c`
Implements the `N_GSM0710` line discipline plus a companion virtual tty driver (`gsmtty*`) for 3GPP 07.10/GSM 07.10 multiplexing over one underlying tty. It multiplexes many DLCIs over one serial link, supports both basic and advanced framing, exposes per-channel tty endpoints, and can repurpose a DLCI as an IP-style `net_device`.

Important symbols and configuration:
- `struct gsm_mux` is the core per-line-discipline state: framing parser, tx queues, timers (`kick_timer`, `t2_timer`, `ka_timer`), pending control command, global config (`t1/t2/t3/n2/k`, `mru/mtu`, `encoding`, `adaption`, `wait_config`, `keep_alive`).
- `struct gsm_dlci` models each logical channel: state machine (`DLCI_*`), tty port, fifo/skb transmit paths, modem signal state, per-channel config (`prio`, `ftype`, `k`, `adaption`, `mtu`), optional network interface.
- Encodings are split between `gsm0_receive()` / `gsm1_receive()` and `gsm_stuff_frame()`, with FCS helpers `gsm_fcs_add*()`.
- Userspace configuration enters through `gsmld_ioctl()` and `gsmtty_ioctl()` using `struct gsm_config`, `gsm_config_ext`, `gsm_dlci_config`, `gsm_netconfig` from `<linux/gsmmux.h>`.

Dependencies and integration role:
- Deeply tied to tty core: line discipline callbacks, `tty_port`, `tty_driver`, `tty_flip`, waitqueues, tty modem semantics.
- Uses workqueues for deferred transmit (`tx_work`), timers for retransmit/open/keepalive, `kfifo` for stream DLCIs, `sk_buff` for framed/network DLCIs, and `net_device` for adaption 3/4 networking.
- Global `gsm_mux[MAX_MUX]` maps tty minors to active muxes; `gsm_register_devices()` exposes DLCIs 1..63 per mux as real tty devices.

Risks and study notes:
- Lifetime and locking are the hard part: `gsm_mux_lock`, `gsm->mutex`, `tx_lock`, `control_lock`, each `dlci->lock`, plus work/timer callbacks and tty callbacks. The file itself still carries TODOs about locking/refcounts/lifetime cleanup.
- State transitions are distributed across timers, inbound frames, and ioctl/open paths; focus on `gsm_dlci_begin_open/close()`, `gsm_dlci_t1()`, `gsm_queue()`, and `gsm_control_*()`.
- Flow control exists at multiple layers: tty XON/XOFF, DLCI modem bits, control-channel `FCOFF/FCON`, and per-DLCI `constipated/throttled`.
- Network mode mutates a DLCI’s adaption/data callback in place (`gsm_create_network()`), so tty/network role switching is stateful and easy to misuse.
