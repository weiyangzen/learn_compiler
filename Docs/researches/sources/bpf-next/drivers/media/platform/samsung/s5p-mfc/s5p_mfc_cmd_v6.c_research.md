# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v6.c

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v6.c`
- Purpose: v6+ command transport and instance-management path, reused by v6/v7/v8/v10/v12.
- Important symbols: `s5p_mfc_cmd_host2risc_v6` writes `HOST2RISC_CMD_V6` and kicks `HOST2RISC_INT_V6`; `s5p_mfc_sys_init_cmd_v6` allocates/writes device context buffer; `s5p_mfc_open_inst_cmd_v6` maps common codec enums to v6/v7/v10 IDs including HEVC/VP9/VP8-enc.
- Dependencies/integration: depends on shared ops for context-buffer allocation and on versioned codec constants from chained register headers.
- Risks/study notes: this file encodes the main codec-ID compatibility matrix across generations; additions here must stay aligned with `formats[]` exposure and variant capability tables elsewhere.
