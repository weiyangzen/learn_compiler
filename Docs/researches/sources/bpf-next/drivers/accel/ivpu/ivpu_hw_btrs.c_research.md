# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw_btrs.c`
- Purpose: buttress-controller implementation: PLL/workpoint management, D0i3, IP reset, frequency discovery, interrupt handling, DCT mailbox support, telemetry access, and failure diagnostics.
- Important symbols: IRQ masks, PLL ratio/frequency math, `ivpu_hw_btrs_freq_ratios_init()`, `ivpu_hw_btrs_wp_drive()`, `ivpu_hw_btrs_d0i3_*()`, `ivpu_hw_btrs_ip_reset()`, IRQ handlers for MTL/LNL, DCT getters/setters, telemetry getters, interrupt mask control.
- Dependencies/integration: uses generation-specific register headers plus common register-I/O helpers; invoked from top-level HW/PM/IRQ code.
- Risks/study notes: several flows are generation-divergent. Recovery is triggered on ATS/UFI/CFI/IMR errors. `diagnose_failure_lnl()` reads `VPU_HW_BTRS_MTL_INTERRUPT_STAT` when masking for LNL, which is visibly suspicious in this file.
