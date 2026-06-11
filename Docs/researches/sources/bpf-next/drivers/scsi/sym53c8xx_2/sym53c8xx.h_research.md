# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym53c8xx.h

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym53c8xx.h`
Purpose: driver-wide configuration header for the SYM53C8XX PCI SCSI driver, translating Kconfig options into compile-time policy and defining the user-tunable setup block.

Important symbols/configuration: `SYM_CONF_DMA_ADDRESSING_MODE`, `SYM_CONF_NVRAM_SUPPORT`, `SYM_CONF_MAX_TAG`, `SYM_CONF_MAX_TAG_ORDER`, `SYM_CONF_MAX_SG`, and `struct sym_driver_setup`. `SYM_LINUX_DRIVER_SETUP` seeds boot defaults; macros like `SYM_SETUP_MAX_TAG` alias fields of the global `sym_driver_setup`.

Dependencies/integration: depends on Kconfig symbols such as `CONFIG_SCSI_SYM53C8XX_DMA_ADDRESSING_MODE`, `CONFIG_SCSI_SYM53C8XX_MAX_TAGS`, and `CONFIG_SCSI_SYM53C8XX_DEFAULT_TAGS`. Other driver files consume these macros to size queues, enable features, and expose proc/user-debug support.

Risks: many behaviors are compile-time-fixed, including SG cap and DMA addressing mode. Some support macros are always enabled in-source rather than Kconfig-driven, which broadens API/debug surface. The setup struct includes `excludes[8]`, hinting device blacklisting logic elsewhere.

Study notes: read this before `sym_fw*` because many script structure sizes and conditionals depend on these constants.
