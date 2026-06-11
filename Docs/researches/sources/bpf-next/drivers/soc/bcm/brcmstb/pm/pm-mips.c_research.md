# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/pm/pm-mips.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/pm-mips.c`
- Purpose: BMIPS-specific suspend/standby/S5 orchestration for Broadcom STB, including AON handshake, CP0 context save/restore, MEMC state handling, and registration of suspend callbacks.
- Important symbols: `struct brcmstb_pm_control ctrl` holds mapped AON/timer/MEMC bases; `brcmstb_pm_handshake()`, `brcmstb_pm_s2()`, `brcmstb_pm_s3()`, `brcmstb_pm_s5()` implement power states; `brcmstb_pm_ops` exposes `.enter/.valid`.
- Dependencies/integration: depends heavily on `pm.h` register definitions and the assembly entry points `brcm_pm_do_s2`, `brcm_pm_do_s3`, `s3_reentry`; maps DT nodes for `brcmstb-aon-ctrl`, DDR PHY, MEMC arbiter, timers; registers with `suspend_set_ops()` and `pm_power_off`.
- Risks: several paths assume `memcs[0]` exists; S3 only snapshots one arbiter (`memc0_rts`), despite allowing multiple MEMCs; lots of raw MMIO and IRQ disabling with minimal validation; cleanup logic returns `PTR_ERR(base)` from whichever mapping failed, so error provenance depends on last assignment.
- Study notes: `brcmstb_pm_standby()` switches exception vectors to `BMIPS_WARM_RESTART_VEC` before entering low power, then restores normal runtime vectoring on resume.
