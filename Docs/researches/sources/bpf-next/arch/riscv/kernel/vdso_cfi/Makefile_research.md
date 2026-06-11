# Research: sources/bpf-next/arch/riscv/kernel/vdso_cfi/Makefile

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso_cfi/Makefile`
Build wrapper for a CFI-enabled copy of the VDSO. It sets `VDSO_CFI_BUILD := 1`, copies the source `.c`/`.S` files from the main VDSO directory into the `vdso_cfi` object directory, includes the main VDSO Makefile, and cleans up copied sources.

Integration role is build-system indirection to produce a second VDSO binary compiled with `-fcf-protection=full` and extra ISA suffixes. Risk is duplication/copy maintenance: this scheme depends on wildcard source copying staying in sync with the main VDSO directory.
