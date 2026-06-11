# Research: sources/bpf-next/drivers/net/usb/cdc_subset.c

Source group: `group-002707-ff9f4d2ab892`
Grouped report: `Docs/researches/groups/group-002707-ff9f4d2ab892_research.md`

## `sources/bpf-next/drivers/net/usb/cdc_subset.c`

Purpose: generic usbnet driver for very simple “CDC subset” or host-to-host USB networking links with minimal control semantics and often random/local MAC usage.

Important symbols/configuration: compile-time `CONFIG_USB_*` blocks selectively include hardware-specific `driver_info` records; only a few devices have custom behavior, notably `m5632_recover()` for ALi M5632 reset recovery and `always_connected()` for PDA-like devices; `products[]` is largely a config-gated mapping from VID/PID to one of several minimal `driver_info` templates.

Dependencies: usbnet core only; no custom RX/TX framing here beyond usbnet defaults.

Integration role: acts as a catch-all for simple bulk-packet networking gadgets/cables that do not need class control messaging or descriptor choreography; driver methods are almost entirely inherited from usbnet.

Risks: support is highly configuration-dependent and the `#warning` indicates a build with no enabled hardware is meaningless; interoperability is explicitly incomplete for some chips/cables; comments note unplug/replug and Windows framing mismatches.

Study notes: this file is mostly policy and device coverage, not logic. Focus on which hardware paths are enabled and what minimal quirks each `driver_info` contributes.
