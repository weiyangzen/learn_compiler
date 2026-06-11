# Research: sources/bpf-next/drivers/soc/mediatek/Kconfig

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/Kconfig`
Purpose: Kconfig menu for MediaTek SoC support under `drivers/soc`, exposing enablement points for CMDQ, DEVAPC, DVFSRC, INFRACFG, PMIC wrapper, regulator coupler, MMSYS, SVS, and SoC info.

Important symbols/config:
- `MTK_CMDQ` is `tristate`, depends on `ARCH_MEDIATEK || COMPILE_TEST`, and selects `MAILBOX`, `MTK_CMDQ_MBOX`, `MTK_INFRACFG`.
- `MTK_MMSYS` depends on `HAS_IOMEM` and on `MTK_CMDQ || MTK_CMDQ=n`, so it can build with or without CMDQ support compiled in.
- `MTK_SOCINFO` defaults `y`, depends on `NVMEM_MTK_EFUSE`, and selects `SOC_BUS`.
- `MTK_REGULATOR_COUPLER` defaults on for `ARCH_MEDIATEK`, but is visible on non-MediaTek only under `COMPILE_TEST`.

Dependencies/integration:
- Encodes cross-subsystem relationships: CMDQ pulls mailbox/infracfg support, PMIC wrapper requires `RESET_CONTROLLER` and `OF`, several features depend on NVMEM/eFuse support.
- This file controls which objects in the local `Makefile` enter the build.

Risks/study notes:
- `select` on infrastructure options means enabling one driver can silently widen the dependency surface.
- `MTK_MMSYS`’s `MTK_CMDQ || MTK_CMDQ=n` dependency is subtle: it allows optional runtime CMDQ use without forcing the helper to be built.
- `MTK_DVFSRC` is hard-gated on `ARCH_MEDIATEK`, unlike several others that support `COMPILE_TEST`.
