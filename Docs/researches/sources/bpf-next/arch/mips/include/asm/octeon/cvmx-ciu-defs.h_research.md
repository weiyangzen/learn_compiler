# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu-defs.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu-defs.h`
Purpose: register definitions for the original Octeon CIU interrupt unit.

Important symbols/configuration:
- `CVMX_CIU_ADDR()` composes MMIO addresses from a base, core selector, mask, and stride.
- Address macros cover enable/sum/fuse/NMI/PCI/reset/timer/mailbox/watchdog registers.
- Inline helpers `CVMX_CIU_MBOX_CLRX()`, `CVMX_CIU_MBOX_SETX()`, `CVMX_CIU_PP_POKEX()`, `CVMX_CIU_WDOGX()` switch addresses by Octeon family.
- Union types describe QLM, JTAG, soft reset, timer, and watchdog registers using `__BITFIELD_FIELD`.

Dependencies:
- Includes `asm/bitfield.h`; relies on `cvmx_get_octeon_family()` and family constants from broader Octeon headers.

Integration role:
- Supplies the low-level MMIO map used by interrupt and platform-control code on older Octeon CIU hardware.

Risks:
- Family-dependent inline address selection means support code must know which CIU generation it is on.
- The bitfield helper macro hides endianness/packing details; consumers need compatible definitions.

Study notes:
- This file mixes interrupt control with a few SoC-management registers because CIU owns them on these chips.
