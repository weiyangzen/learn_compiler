# Research: sources/bpf-next/include/linux/ipmi.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ipmi.h`
Purpose: top-level IPMI messaging/user API for kernel clients of the IPMI stack. Important symbols: opaque `struct ipmi_user`, message container `struct ipmi_recv_msg`, callback vtable `struct ipmi_user_hndl`, user lifecycle (`ipmi_create_user()`, `ipmi_destroy_user()`), request variants, command registration, maintenance/event controls, SMI watcher registration, address helpers, `struct ipmi_smi_info`, and panic-path send helper. Dependencies: UAPI IPMI types, linked lists, devices/ACPI, and separate SMI-layer types; integration role is between IPMI users (watchdog, firmware, sensor drivers) and the message handler. Risks/study notes: comments spell out callback-context restrictions and panic/maintenance special cases; many routines depend on correct async ownership, especially `ipmi_recv_msg.done` and the "supplied message" no-allocation paths.
