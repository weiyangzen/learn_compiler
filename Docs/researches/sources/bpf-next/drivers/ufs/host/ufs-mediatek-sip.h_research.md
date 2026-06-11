# Research: sources/bpf-next/drivers/ufs/host/ufs-mediatek-sip.h

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek-sip.h`
- Purpose: header-only wrapper around MediaTek secure monitor calls used for UFS power, reset, crypto, SRAM, MPHY, and MTCMOS control.
- Important symbols: `MTK_SIP_UFS_CONTROL`, per-command bits like `UFS_MTK_SIP_DEVICE_RESET`, `...CRYPTO_CTRL`, `...MPHY_CTRL`, `...MTCMOS_CTRL`; `struct ufs_mtk_smc_arg`; convenience macros such as `ufs_mtk_crypto_ctrl()` and `ufs_mtk_mtcmos_ctrl()`.
- Dependencies: requires MediaTek SMC service definitions and `arm_smccc_smc()`.
- Integration role: abstracts firmware-mediated hardware control for `ufs-mediatek.c`, keeping the call sites short and consistent.
- Risks: macros hide argument ordering and error handling; all return status is out-of-band in `arm_smccc_res`, so callers must remember to inspect `res.a0/a1`.
- Study notes: these calls are part of the platform ABI even though they are not normal MMIO/register accesses.
