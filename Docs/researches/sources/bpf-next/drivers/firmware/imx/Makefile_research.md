# Research: sources/bpf-next/drivers/firmware/imx/Makefile

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/imx/Makefile`
Build role: assembles i.MX firmware drivers, with `imx-scu.o` plus helper objects (`misc.o`, `imx-scu-irq.o`, `rm.o`, `imx-scu-soc.o`) under `CONFIG_IMX_SCU`, and separate SCMI protocol modules. Integration role: reflects the SCU split between transport/core and service helper objects.
