# Research: sources/bpf-next/rust/helpers/usb.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/usb.c`
Purpose: Exposes `interface_to_usbdev()`.

Important symbols/configuration: `rust_helper_interface_to_usbdev`.

Dependencies/integration: Supports Rust USB driver code.

Risks: Pointer lifetime tied to interface/device ownership.

Study notes: Single bridge helper.
