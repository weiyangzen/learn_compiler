# Research: sources/bpf-next/drivers/net/ethernet/mediatek/Makefile

Source group: `group-002546-9908dea6eba1`
Grouped report: `Docs/researches/groups/group-002546-9908dea6eba1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/Makefile`
Purpose: object composition for MediaTek Ethernet drivers.

Important symbols/configuration: `mtk_eth.o` is the aggregate object for `CONFIG_NET_MEDIATEK_SOC`, built from `mtk_eth_soc.o`, `mtk_eth_path.o`, `mtk_ppe.o`, `mtk_ppe_debugfs.o`, and `mtk_ppe_offload.o`; WED adds `mtk_wed.o`, `mtk_wed_mcu.o`, `mtk_wed_wo.o`, plus `mtk_wed_debugfs.o` under `CONFIG_DEBUG_FS`; `mtk_wed_ops.o` is built directly under `CONFIG_NET_MEDIATEK_SOC_WED`; `mtk_star_emac.o` is independent under `CONFIG_NET_MEDIATEK_STAR_EMAC`.

Dependencies: tightly coupled to the Kconfig symbols above. The WED split shows that some WED-facing code is linked into `mtk_eth.o`, while `mtk_wed_ops.o` is emitted separately.

Integration role: this is the build graph for the MediaTek networking subset. It shows that `mtk_eth_path.c` is a support library consumed by the main SoC driver, and that PPE/offload and WED are first-class parts of the MediaTek Ethernet stack rather than optional leaf utilities.

Risks: mixed linkage for WED (`mtk_eth-*` plus standalone `obj-$(CONFIG_NET_MEDIATEK_SOC_WED)`) means symbol ownership and init ordering matter; changing Kconfig without matching Makefile updates could easily leave dead references or unbuilt helpers.

Study notes: when tracing runtime behavior from `mtk_eth_soc.c`, assume path setup, PPE offload, and optionally WED are part of the same driver image whenever `CONFIG_NET_MEDIATEK_SOC` is enabled.
