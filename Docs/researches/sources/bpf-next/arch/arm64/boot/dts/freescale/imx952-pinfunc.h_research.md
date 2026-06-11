# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-pinfunc.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx952-pinfunc.h`
- Purpose: i.MX952 pinmux binding header defining per-pad alternate functions via the same five-cell tuple used by other NXP i.MX pinctrl headers.
- Important symbols/configuration: visible groups include `WAKEUPMIX_TOP`, `AONMIX_TOP`, `NETCMIX_TOP`, `HSIOMIX_TOP`, `AUDMIX`, `USDHC`, `XSPI1_A`, `XSPI_SLV`, `SAI`, `CAN`, `FLEXIO`, `GPIO`, and `CCMSRCGPCMIX_TOP`; compared with i.MX95, namespaces and signal labels are more mix-domain-qualified.
- Dependencies/integration role: DTS pinctrl nodes use these tuples directly; the binding depends on exact register offsets and daisy-chain input selectors understood by the i.MX952 pinctrl driver/hardware.
- Risks/study notes: like all pinfunc tables, this is easy to misuse because many pads expose the same peripheral on different alternates; the `WAKEUPMIX_TOP_*` and `XSPI_SLV_*` naming suggests integration across multiple hardware islands, so reviewing the signal’s mix domain matters, not just the peripheral name.
