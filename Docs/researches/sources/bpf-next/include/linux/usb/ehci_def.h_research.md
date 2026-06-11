# Research: sources/bpf-next/include/linux/usb/ehci_def.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/ehci_def.h`
Purpose: register-level EHCI host controller definition header. Important symbols are `struct ehci_caps`, `struct ehci_regs`, and a large collection of bit extraction/manipulation macros for capabilities, command/status, port status/control, USB mode, and vendor/Moorestown/Broadcom quirks. Dependencies include `ehci-dbgp.h` and external helpers like `ehci_big_endian_capbase()`. Integration role is binary/MMIO layout used by EHCI host controller drivers and low-level debug code. Risk: endian-sensitive register packing and unioned register maps make this header easy to misuse if the controller variant is not correctly identified.
