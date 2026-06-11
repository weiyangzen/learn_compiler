# Research: sources/bpf-next/drivers/net/wwan/Kconfig

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/Kconfig`
- Purpose: Kconfig menu for WWAN core and several WWAN drivers.
- Important symbols: `CONFIG_WWAN`, `CONFIG_WWAN_DEBUGFS`, `CONFIG_WWAN_HWSIM`, `CONFIG_MHI_WWAN_CTRL`, `CONFIG_MHI_WWAN_MBIM`, `CONFIG_QCOM_BAM_DMUX`, `CONFIG_RPMSG_WWAN_CTRL`, `CONFIG_IOSM`, `CONFIG_MTK_T7XX`.
- Dependencies/integration: `WWAN` gates the submenu; individual drivers declare bus/platform deps and some `select RELAY` or `NET_DEVLINK` integration.
- Risks: build availability is dependency-heavy, especially for MHI/RPMSG/PCI; `WWAN_DEBUGFS` is `default y` only when enabled and `DEBUG_FS` exists.
- Study notes: `IOSM` and `MTK_T7XX` are the WWAN drivers visible elsewhere in this subset; `MHI_WWAN_MBIM` documents rtnetlink link creation for extra MBIM sessions.
