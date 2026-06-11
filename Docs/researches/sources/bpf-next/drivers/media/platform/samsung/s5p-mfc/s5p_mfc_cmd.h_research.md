# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd.h`
- Purpose: shared command interface definition between common control code and version-specific host-to-RISC command implementations.
- Important symbols: `MAX_H2R_ARG`, `struct s5p_mfc_cmd_args`, and `struct s5p_mfc_hw_cmds` with callbacks for init/sleep/wakeup/open/close.
- Dependencies/integration: used by `s5p_mfc_ctrl.c` through `s5p_mfc_hw_call(dev->mfc_cmds, ...)`.
- Risks/study notes: abstraction is intentionally small; newer hardware that needs extra command families would require extending this interface or routing through ops instead.
