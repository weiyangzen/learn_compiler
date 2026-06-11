# Research: sources/bpf-next/arch/powerpc/platforms/52xx/mpc5200_simple.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/mpc5200_simple.c`
Purpose: generic machine definition for simple MPC52xx boards whose firmware already established clocks/GPIO and optional watchdog-reset safety. Important symbols: `mpc5200_simple_setup_arch()` mapping common devices and configuring XLB, supported compatibility `board[]`, and the generic `define_machine`. Dependencies are the shared MPC52xx arch, PCI discovery, and PIC helpers. Integration role: minimal DT-based board selection without custom quirk logic. Study note: unlike 44x generic code, this file relies purely on `define_machine(.compatibles = board)` rather than a separate `.probe`.
