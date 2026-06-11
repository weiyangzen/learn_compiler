# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_ctrl.c

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_ctrl.c`
- Purpose: hardware lifecycle/control layer: firmware allocation/loading, reset/init/deinit, sleep/wakeup, and MFC instance open/close orchestration.
- Important symbols: `s5p_mfc_load_firmware`, `s5p_mfc_reset`, `s5p_mfc_init_hw`, `s5p_mfc_sleep`, `s5p_mfc_wakeup`, `s5p_mfc_open_mfc_inst`, `s5p_mfc_close_mfc_inst`.
- Dependencies/integration: bridges common driver state with `mfc_cmds`, `mfc_ops`, MMIO register access, PM clock control, and firmware files named by the selected variant.
- Risks/study notes: firmware handling is variant-sensitive, especially v12 reload behavior. Reset/wakeup sequencing differs across generations and depends on `dev->risc_on`; this is a likely fault line for suspend/resume or second-open bugs.
