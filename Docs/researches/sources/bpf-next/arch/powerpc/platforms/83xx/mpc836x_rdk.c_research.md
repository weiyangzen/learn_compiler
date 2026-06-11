# Research: sources/bpf-next/arch/powerpc/platforms/83xx/mpc836x_rdk.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/mpc836x_rdk.c`
Purpose: minimal board wrapper for MPC8360E RDK. Important symbols: `mpc836x_rdk_setup_arch()` delegating to `mpc83xx_setup_arch()`, machine device initcall for standard OF device population, and the machine definition. Dependencies are generic 83xx helpers, IPIC, PCI, and QE headers included for surrounding platform context. Integration role: no board-local quirks beyond compatibility selection. Study note: this is among the thinnest board files in the subset.
