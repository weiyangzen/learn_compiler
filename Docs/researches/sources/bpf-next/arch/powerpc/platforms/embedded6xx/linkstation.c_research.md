# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/linkstation.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/linkstation.c`
Purpose: Buffalo Linkstation/Kurobox board support.

Important symbols/configuration: `define_machine(linkstation)`, OF platform population, MPC10x PCI bridge setup, MPIC ISU assignment, and AVR-mediated restart/power-off sequences.

Dependencies: MPIC, indirect PCI, `mpc10x.h`, UART-to-AVR helpers from `ls_uart.c`.

Integration role: connects board-level power-management and PHB discovery to common embedded 6xx infrastructure.

Risks: AVR command protocol is hard-coded and assumed reliable. PCI config base addresses are fixed. Bridge enumeration warns on missing `bus-range` but still uses defaults.

Study notes: study with `ls_uart.c`; that file provides the out-of-band microcontroller channel that makes restart/power-off work.
