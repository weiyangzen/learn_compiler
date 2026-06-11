# Research: sources/bpf-next/drivers/scsi/bfa/bfi_reg.h

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfi_reg.h`
- Purpose: ASIC register map for QLogic/Brocade BR-series adapters, covering host interrupt/status/mask registers, PLL control, semaphores, mailbox/LPU command channels, GPIO/PSS control, and Catapult-2 (`CT2_*`) specific register blocks.
- Important symbols: per-function interrupt/mask/page registers (`HOSTFN*`), PLL bitfield builders (`__APP_PLL_*`, `__APP_PLL_SCLK_*`), function personality bits (`FNC_PERS_REG` and `__F[0-3]_*`), queue/interrupt masks (`__HFN_INT_*`), and shared semaphore aliases reused as IOC heartbeat/state locations (`BFA_IOC*_STATE_REG`, `BFA_FW_USE_COUNT`).
- Integration/risk/study notes: pure hardware ABI header, so macro values and bit shifts are contract-critical; it mixes multiple ASIC generations in one namespace, including duplicate/near-duplicate macro names. One visible sharp edge is `__APP_PLL_LCLK_FBCNT(_v)` using `__APP_PLL_SCLK_FBCNT_SH`, which is likely intentional only if both shifts match, otherwise it is a latent register-programming bug.
