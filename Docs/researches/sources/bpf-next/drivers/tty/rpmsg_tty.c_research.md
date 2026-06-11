# Research: sources/bpf-next/drivers/tty/rpmsg_tty.c

Source group: `group-003376-275a30622ffc`
Grouped report: `Docs/researches/groups/group-003376-275a30622ffc_research.md`

## `sources/bpf-next/drivers/tty/rpmsg_tty.c`
- **Purpose:** Exposes RPMsg channels named `"rpmsg-tty"` as Linux tty devices so userspace can treat RPMsg endpoints like serial ports.
- **Important symbols/config:** `RPMSG_TTY_NAME`, `MAX_TTY_RPMSG`, `tty_idr`/`idr_lock`, `struct rpmsg_tty_port`, `rpmsg_tty_cb()`, `rpmsg_tty_probe()/remove()`, `rpmsg_tty_write()`.
- **Dependencies:** RPMsg bus (`struct rpmsg_driver`, `rpmsg_trysend`, `rpmsg_get_mtu`), tty core (`tty_port`, flip buffer insertion, `tty_port_register_device`), IDR allocation for dynamic tty indices.
- **Integration role:** Module init allocates/registers a dynamic tty driver, then registers an RPMsg driver. Each RPMsg device instance becomes a `/dev/ttyRPMSG*` endpoint backed by a `tty_port`.
- **Risks:** No flow control beyond RPMsg MTU/availability. `rpmsg_tty_write()` may return short writes or `-ENOMEM` from `rpmsg_trysend()`. `rpmsg_tty_install()` assumes the `tty->index` still resolves in the IDR.
- **Study notes:** The data path is asymmetric: inbound RPMsg frames go through `rpmsg_tty_cb()` into flip buffers; outbound tty writes are sliced to `rpmsg_get_mtu()` and sent non-blockingly.
