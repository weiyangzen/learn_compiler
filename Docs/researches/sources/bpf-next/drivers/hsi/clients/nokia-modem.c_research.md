# Research: sources/bpf-next/drivers/hsi/clients/nokia-modem.c

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/clients/nokia-modem.c`
Purpose: Nokia modem integration driver that sits on an HSI client device, manages modem reset IRQ/GPIO exposure, and dynamically instantiates the `ssi-protocol` and `cmt-speech` child HSI clients.

Important symbols/configuration: module param `pm`; `struct nokia_modem_device` holds IRQ/tasklet/GPIOs and child client pointers; `nokia_modem_gpio_probe` exports named GPIOs from DT; `do_nokia_modem_rst_ind_tasklet` forwards reset indication to `ssip_reset_event`; `nokia_modem_probe` creates and attaches two child clients using `hsi_new_client`; OF match table covers N900/N950/N9 compatibles.

Dependencies: device tree, GPIO consumer/export APIs, IRQ/tasklets, HSI core, and SSI protocol API. It assumes the presence of client drivers named `"ssi-protocol"` and `"cmt-speech"`.

Integration role: this is a board-level composition driver, not a transport implementation. It turns one modem-facing HSI endpoint plus DT-described GPIO/IRQ resources into a working modem stack by spawning the lower-level protocol clients and bridging reset events to SSI protocol state.

Risks: probe ordering matters because `device_attach` may return 0 and force `-EPROBE_DEFER`; GPIO export creates userspace-visible sysfs links, so cleanup must stay symmetric; reset handling uses a tasklet rather than threaded IRQ, which keeps logic small but constrains future work; `enable_irq_wake()` is not checked for failure here.

Study notes: read this as orchestration glue. Most substantive protocol behavior lives in the spawned `ssi_protocol` and `cmt_speech` drivers; this file mainly wires platform resources and lifecycle together.
