# Research: sources/bpf-next/arch/mips/alchemy/Kconfig

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/Kconfig`
Defines the Alchemy machine-type choice under `CONFIG_MIPS_ALCHEMY`: `MIPS_MTX1`, `MIPS_DB1XXX`, `MIPS_XXS1500`, and `MIPS_GPR`.

Each board symbol selects only the minimal visible capabilities such as `HAVE_PCI`, `GPIOLIB`, `SYS_SUPPORTS_LITTLE_ENDIAN`, and `SYS_HAS_EARLY_PRINTK`. Integration role is board-level branching beneath the broader Alchemy platform family. Risk is low; the visible logic is straightforward.
