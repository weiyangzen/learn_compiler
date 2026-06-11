# Research: sources/bpf-next/drivers/pinctrl/bcm/Makefile

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/Makefile`
- Build manifest for Broadcom pinctrl drivers. Each `obj-$(CONFIG_...) += ...` line wires a Kconfig symbol to a translation unit.
- Relevant entries here include `pinctrl-bcm281xx.o` for `CONFIG_PINCTRL_BCM281XX`, plus many peer Broadcom drivers (`bcm2835`, `bcm4908`, `bcm63xx`, `brcmstb`, `iproc`, `cygnus`, `ns`, `nsp`, etc.).
- Integration role: Kbuild uses this file after Kconfig resolution to determine which Broadcom pinctrl objects enter the kernel image or module set.
- Risks and study notes: it exposes cross-file build relationships only. The presence of `CONFIG_PINCTRL_BCM2712` without a matching symbol in the provided Kconfig snippet suggests the manifest is larger than the subset shown; avoid assuming full coverage from this excerpt alone.
