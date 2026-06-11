# Research: sources/bpf-next/drivers/pinctrl/sunxi/Makefile

Source group: `group-003063-dba0b2cd99e5`
Grouped report: `Docs/researches/groups/group-003063-dba0b2cd99e5_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/Makefile`
Build manifest for the Allwinner pinctrl subtree.

Important symbols/configuration: always builds shared core objects `pinctrl-sunxi.o` and `pinctrl-sunxi-dt.o`; conditionally builds one SoC object per `CONFIG_PINCTRL_*` symbol.

Dependencies/integration: directly mirrors `Kconfig`; each SoC driver file contributes static pin tables plus a platform driver registration.

Risks: Kconfig/Makefile skew will silently drop support or leave dead config symbols; object ordering is simple, so all SoC specialization must happen inside the individual drivers.

Study notes: newer SoCs using DT-generated tables still depend on the same two shared core objects.
