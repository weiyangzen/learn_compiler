# Research: sources/bpf-next/arch/powerpc/platforms/83xx/mpc834x_itx.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/mpc834x_itx.c`
Purpose: board file for MPC834x ITX, with one extra localbus OF probe on top of common 83xx device declaration. Important symbols: `mpc834x_itx_ids[]`, `mpc834x_itx_declare_of_platform_devices()`, `mpc834x_itx_setup_arch()` adding USB config, and the machine definition. Dependencies are common 83xx arch, FSL PCI, OF platform probing, and 834x USB helper code. Integration role: board-local device init extends the default SoC/simple-bus population with `fsl,pq2pro-localbus` probing. Study note: comments note that PCI initialization responsibility lives with the bootloader for this board class.
