# Research: sources/bpf-next/arch/powerpc/kernel/idle_6xx.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/idle_6xx.S`
Purpose: 6xx/7xxx idle implementation plus early per-CPU nap-state save area initialization and restore glue after wake. Important symbols are `init_idle_6xx`, `ppc6xx_idle`, `power_save_ppc32_restore`, and saved arrays `nap_save_msscr0`/`nap_save_hid1`; feature fixups gate behavior for `CPU_FTR_CAN_NAP`, `CPU_FTR_CAN_DOZE`, `CPU_FTR_NAP_DISABLE_L2_PR`, `CPU_FTR_DUAL_PLL_750FX`, and AltiVec. Dependencies/integration: HID/MSSCR SPRs, `powersave_nap`, thread-local `_TLF_NAPPING`, and 32-bit exception return code; risks are hardware-erratum sensitivity, prefetch/PLL side effects, and the intentionally infinite sleep loop that depends on exception fixup redirecting return.
