# Research: sources/bpf-next/drivers/net/can/usb/kvaser_usb/Makefile

Source group: `group-002362-6373b3e46757`
Grouped report: `Docs/researches/groups/group-002362-6373b3e46757_research.md`

## `sources/bpf-next/drivers/net/can/usb/kvaser_usb/Makefile`
- Purpose: Kbuild aggregation for the Kvaser USB CAN driver family behind `CONFIG_CAN_KVASER_USB`.
- Important configuration: builds a single `kvaser_usb.o` from `kvaser_usb_core.o`, `kvaser_usb_devlink.o`, `kvaser_usb_leaf.o`, and `kvaser_usb_hydra.o`.
- Integration role: shows a split architecture with a shared core, shared devlink support, and two protocol backends (`leaf` and `hydra`).
- Study notes: no build-time conditionals here; platform selection is entirely runtime via USB product IDs and backend ops tables.
