# Research: sources/bpf-next/drivers/net/can/Makefile

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/Makefile`
- Purpose: build manifest for the CAN driver subtree.
- Important symbols/configuration: `obj-$(CONFIG_...)` lines map Kconfig symbols to objects/subdirectories; unconditional `obj-y += dev/ esd/ rcar/ ...` pulls shared or nested directories into the tree; `subdir-ccflags-$(CONFIG_CAN_DEBUG_DEVICES) += -DDEBUG` enables debug logging globally for this subtree.
- Dependencies: directly coupled to Kconfig symbol names from `drivers/net/can/Kconfig` and child directories’ own Makefiles.
- Integration role: turns configuration choices into linked objects/modules, including nested driver families like `c_can/`, `m_can/`, `usb/`, and `spi/`.
- Risks: unconditional `obj-y` entries mean some directory traversal happens regardless of per-driver module selection; actual object inclusion still depends on child Makefiles and configs.
- Study notes: useful for mapping a config symbol to a source path quickly, especially for multi-object drivers like `c_can`.
