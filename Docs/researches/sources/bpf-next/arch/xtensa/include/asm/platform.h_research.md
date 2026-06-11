# Research: sources/bpf-next/arch/xtensa/include/asm/platform.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/platform.h`
Purpose: declares early/board hooks (`platform_init`, `platform_setup`, `platform_idle`, `platform_calibrate_ccount`, `cpu_reset`). Dependencies: boot tags via `bp_tag_t`. Integration role: setup, idle, clock calibration, and reset paths call into platform code through this narrow ABI. Risks/study notes: almost entirely interface-only; behavior depends on platform overrides.
