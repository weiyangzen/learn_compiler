# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd.c

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd.c`
- Purpose: tiny dispatcher selecting the hardware command vtable at probe time.
- Important symbols: `s5p_mfc_init_hw_cmds`, `IS_MFCV6_PLUS`, `dev->mfc_cmds`.
- Dependencies/integration: depends on `s5p_mfc_cmd_v5.h` and `s5p_mfc_cmd_v6.h`; called from probe before hardware use.
- Risks/study notes: simple but foundational; an incorrect variant test would route every command through the wrong register protocol.
