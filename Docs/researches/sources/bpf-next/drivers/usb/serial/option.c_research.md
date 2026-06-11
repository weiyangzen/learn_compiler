# Research: sources/bpf-next/drivers/usb/serial/option.c

Source group: `group-003456-010c84fa6dc0`
Grouped report: `Docs/researches/groups/group-003456-010c84fa6dc0_research.md`

## `sources/bpf-next/drivers/usb/serial/option.c`
Purpose: USB serial driver for GSM/modem-class devices built on the `usb-serial` core plus `usb-wwan` helpers. In this visible subset, the main job is device matching and interface filtering rather than custom data-path logic.

Important symbols/configuration: `option_ids[]` is the dominant artifact, mapping a very large vendor/product matrix to this driver. `driver_info` bit flags encode per-interface policy: `RSVD(ifnum)` skips reserved interfaces, `NCTRL(ifnum)` disables modem-control requests for selected interfaces, `NUMEP2` requires exactly two endpoints, and `ZLP` enables zero-length-packet handling. `option_1port_device` wires standard `usb_wwan_*` operations into a 1-port serial driver. `option_probe()` rejects mass-storage and reserved/network interfaces, persists flags via `usb_set_serial_data()`, and `option_attach()` converts those flags into `usb_wwan_intf_private` settings (`use_send_setup`, `use_zlp`).

Dependencies: kernel USB/TTY/serial headers, `usb-wwan.h`, and `usb_serial` framework callbacks. Runtime behavior depends heavily on `usb_wwan_*` helpers for open/close/read/write/suspend/resume and per-port private state.

Integration role: this driver is a routing layer between hundreds of modem USB compositions and the generic WWAN serial implementation. Matching accuracy comes mostly from `option_ids[]` plus interface-class/interface-number heuristics, letting the same core logic service many modem families.

Risks: the ID table is large and policy is encoded compactly in bitfields, so regressions are likely when adding new products or changing interface numbering assumptions. `driver_info` is cast through `void *` storage, so correctness depends on consistent use of small flag values. `option_instat_callback()` assumes a specific interrupt payload layout (`0xA1`/`0x20`) and updates DCD/DSR/RI/CTS state directly; malformed or variant notifications could silently degrade signal handling.

Study notes: the most important thing to understand is the contract between `driver_info` flags and the generic `usb_wwan` backend. When researching a specific modem, start with its `option_ids[]` entry, then trace how `option_probe()` and `option_attach()` transform that entry into reserved-interface filtering and modem-control behavior.
