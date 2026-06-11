# Research: sources/bpf-next/drivers/sbus/char/display7seg.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/display7seg.c`
- Purpose: miscdevice driver for the Sun CP1400/CP1500 7-segment display and alarm/flip bits.
- Important symbols/configuration: module param `sol_compat`; `struct d7s` with MMIO register and remembered default flip state; ioctls `D7SIOCWR`, `D7SIOCRD`, `D7SIOCTM`.
- Dependencies: platform OF matching on `"display7seg"`, miscdevice layer, MMIO access, and hardware bit definitions from `<asm/display7seg.h>`.
- Integration role: user-visible char device exposing direct register-level control with optional Solaris-compatibility behavior.
- Risks: single global `d7s_device` permits only one device instance; release/remove behavior is subtle around flip restoration and `sol_compat`; ioctl path does not validate unknown commands beyond falling through with success `0` if unmatched in switch, since no default error is set.
- Study notes: the code treats OBP property `d7s-flipped?` as authoritative default state and re-applies it on attach and, conditionally, on last close/remove.
