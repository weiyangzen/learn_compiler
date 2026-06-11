# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v5.c

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v5.c`
- Purpose: v5-specific command transport and instance-management commands.
- Important symbols: `s5p_mfc_cmd_host2risc_v5` busy-waits for `S5P_FIMV_H2R_CMD_EMPTY`, `s5p_mfc_sys_init_cmd_v5`, `s5p_mfc_open_inst_cmd_v5`, `s5p_mfc_close_inst_cmd_v5`, and the static `s5p_mfc_cmds_v5` table.
- Dependencies/integration: depends on v5 register layout from `regs-mfc.h`; maps common codec enums to v5 firmware codec IDs and passes context buffer offsets/sizes.
- Risks/study notes: command submission is polling-based with `MFC_BW_TIMEOUT`; wrong codec mapping or context address fields will fail instance creation in firmware, not in software type checking.
