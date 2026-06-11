# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/Kconfig

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/Kconfig`
- Purpose: top-level Kconfig menu for Qualcomm Ethernet drivers.
- Important symbols/config: `NET_VENDOR_QUALCOMM` vendor menu, feature toggles `QCA7000`, `QCA7000_SPI`, `QCA7000_UART`, `QCOM_EMAC`, `QCOM_PPE`, and nested `source "drivers/net/ethernet/qualcomm/rmnet/Kconfig"`.
- Dependencies: hardware/firmware prerequisites are encoded in `depends on` and `select` clauses, e.g. `SPI_MASTER && OF` for `QCA7000_SPI`, `HAS_DMA && HAS_IOMEM` for `QCOM_EMAC`, and `COMMON_CLK && OF` plus `ARCH_QCOM || COMPILE_TEST` for `QCOM_PPE`.
- Integration role: build-time entry point controlling which Qualcomm Ethernet subdrivers appear in the kernel configuration and what helper subsystems they pull in.
- Risks: `QCOM_EMAC` is `obj-y += emac/` in the Makefile, so the subdir is always entered, but the actual object only builds when `CONFIG_QCOM_EMAC` is set; this is normal Kbuild behavior, not a bug.
- Study notes: the help text is descriptive enough to infer the intended hardware scope: QCA7000 SPI/UART are protocol transports, while `QCOM_EMAC` and `QCOM_PPE` are full MAC/switch-class drivers.
