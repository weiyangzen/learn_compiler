# Research: sources/bpf-next/drivers/firmware/Makefile

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/Makefile`
- Purpose: build manifest for firmware drivers.
- Important symbols/config: `obj-$(CONFIG_...)` lines map Kconfig symbols to compilation units; notable entries include `arm_scpi.o`, `arm_sdei.o`, `qemu_fw_cfg.o`, `ti_sci.o`, `turris-mox-rwtm.o`; always-recursed subdirs via `obj-y += arm_ffa/ arm_scmi/ ...`.
- Dependencies/integration: encodes the translation from Kconfig enablement to linked objects and subdirectory traversal.
- Risks: the unusual filename `thead,th1520-aon.o` is intentional build naming and ABI-relevant for object/module identity; subdir `obj-y` means those directories are always visited, with internal gating handled beneath.
- Study notes: pair with the top-level `Kconfig` to understand what is merely discoverable versus actually compiled.
