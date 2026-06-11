# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8188.h

Source group: `group-003009-3d37970a542c`
Grouped report: `Docs/researches/groups/group-003009-3d37970a542c_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8188.h`

- Purpose: provides `mtk_pins_mt8188[]`, the MT8188-specific pad/function catalog for the MediaTek pinctrl subsystem.
- Important symbols/configuration: `GPIO0` through `GPIO189` are described; `GPIO177-189` are `DRV_FIXED` placeholders with `MTK_FUNCTION(0, NULL)`. Function names now embed direction/domain/bank hints such as `O_`, `I0_`, `I1_`, `B0_`, and `B1_`.
- Dependencies: still fully driven by `pinctrl-paris.h`; the richer naming convention is data-only here, but downstream users must match these exact strings.
- Integration role: much broader SoC fabric coverage than older files, including HDMI/eDP/DP, GbE, PCIe, USB multi-port signals, APU/VPU/IPU/MCUPM/SCP/SSPM JTAG routes, multiple SPI masters, TDM/I2S/DMIC/SPDIF audio, PWRAP, and sensor/power-good lines.
- Risks: the encoded naming scheme is dense and easy to mis-edit because semantic meaning is pushed into strings instead of separate metadata. The `DRV_FIXED` tail again requires callers to handle reserved pads. The closing `#endif` comment does not exactly match the include guard name, which is harmless but shows this file is data-heavy and easy to drift.
- Study notes: MT8188 is the clearest example here of MediaTek moving toward domain-aware signal names. Compare it with MT8186 if you want to see how naming complexity grew without changing the underlying descriptor pattern.
