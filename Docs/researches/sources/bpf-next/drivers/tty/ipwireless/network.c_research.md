# Research: sources/bpf-next/drivers/tty/ipwireless/network.c

Source group: `group-003374-441932b2f89c`
Grouped report: `Docs/researches/groups/group-003374-441932b2f89c_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/network.c`
- Purpose: PPP/network adaptation layer for the IPWireless card. It connects hardware packet/control events to Linux PPP and to associated TTYs.
- Important symbols/configuration: `struct ipw_network` tracks the hardware pointer, active `ppp_channel`, per-channel associated TTYs, PPP flow-control state, ioctl state (`flags`, `rbits`, `xaccm`, `raccm`, `mru`), and online/offline work items. `MAX_ASSOCIATED_TTYS` limits fanout per channel.
- Dependencies: Linux PPP core (`ppp_channel`, `ppp_register_channel`, `ppp_input`, `ppp_output_wakeup`), skb allocation, workqueues, spinlocks/mutexes, and internal hardware/TTY hooks.
- Integration role: outbound PPP frames go through `ipwireless_ppp_start_xmit()` into `ipwireless_send_packet()` on `IPW_CHANNEL_RAS`; inbound hardware packets are either delivered to PPP when the modem tty is online and DCD is asserted, or copied to attached TTYs. `do_go_online()`/`do_go_offline()` lazily register and unregister PPP channels in workqueue context.
- Risks: concurrency is non-trivial. `ppp_channel` is protected by both `lock` and `close_lock`; packet TX completion mutates queue counters asynchronously. `ipwireless_ppp_start_xmit()` increments `outgoing_packets_queued` before send and returns `0` on send failure without visibly compensating that counter, so queue accounting deserves scrutiny. PPP ioctl handling is largely compatibility scaffolding and comments admit it is “not actually used”.
- Study notes: the key behavioral split is “RAS as PPP when modem online” vs “RAS as plain tty data otherwise”. Track `ras_control_lines`, `ipwireless_tty_is_modem()`, and `IPW_CONTROL_LINE_DCD`.
