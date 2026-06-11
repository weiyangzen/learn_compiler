# Research: sources/bpf-next/drivers/usb/storage/unusual_devs.h

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/storage/unusual_devs.h`
- Purpose: master unusual-device database for usb-storage, including vendor/product/revision matching, override subclass/transport, init hooks, and quirk flags.
- Important content: macro-driven entries, `COMPLIANT_DEV` distinction for “works correctly” capacity entries, optional `NO_SDDR09` gating, inclusion of `unusual_uas.h`, and fallback `USUAL_DEV` protocol/transport tuples at the end.
- Dependencies: requires includer-defined `UNUSUAL_DEV`/`COMPLIANT_DEV`/`USUAL_DEV`; references many init routines and quirk bits defined elsewhere.
- Integration role: included by both `usb.c` and `usual-tables.c`, so a single source populates the runtime unusual-device metadata and the USB ID table.
- Risks: this is policy-heavy kernel ABI data. A single wrong flag can change inquiry emulation, locking, READ CAPACITY behavior, UAS suppression, write cache policy, or protocol selection.
- Study notes: comments are operationally valuable; many entries document why a flag exists, especially for `US_FL_IGNORE_RESIDUE`, `US_FL_FIX_CAPACITY`, `US_FL_NO_*`, `US_FL_GO_SLOW`, and init-function-based mode switching.
