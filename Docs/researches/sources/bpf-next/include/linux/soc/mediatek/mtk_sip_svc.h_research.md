# Research: sources/bpf-next/include/linux/soc/mediatek/mtk_sip_svc.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/mtk_sip_svc.h`
- Purpose: MediaTek SiP SMC call-number definitions.
- Important symbols: standard error codes, `MTK_SIP_SMC_CONVENTION`, `MTK_SIP_SMC_CMD(fn_id)`, and command IDs for DVFSRC and IOMMU control.
- Dependencies/integration: expects ARM SMCCC macros/types from external includes at call sites; convention switches between SMC32 and SMC64 based on `CONFIG_ARM64`.
- Risks/study notes: no include for SMCCC symbols here, so transitive inclusion matters. Function IDs are hard ABI with firmware/secure monitor.
