# Research: sources/bpf-next/drivers/firmware/broadcom/Kconfig

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/broadcom/Kconfig`
- Purpose: Kconfig entry points for Broadcom firmware helpers: NVRAM parsing, SPROM fallback population, and BNXT OP-TEE firmware management.
- Important configuration: `BCM47XX_NVRAM` is the base parser, `BCM47XX_SPROM` depends on it and selects `GENERIC_NET_UTILS`, and `TEE_BNXT_FW` is a tristate gated by Broadcom iProc + OP-TEE or `COMPILE_TEST`.
- Dependencies/integration: the file establishes the build/runtime feature graph for `bcm47xx_nvram.c`, `bcm47xx_sprom.c`, and `tee_bnxt_fw.c`.
- Risks/study notes: `BCM47XX_SPROM` is unusable without `BCM47XX_NVRAM`; `TEE_BNXT_FW` defaulting on `ARCH_BCM_IPROC` makes secure-firmware support opt-out on that platform.
