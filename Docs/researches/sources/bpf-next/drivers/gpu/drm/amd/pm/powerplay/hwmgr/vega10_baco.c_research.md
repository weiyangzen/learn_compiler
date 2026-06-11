# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.c

Source group: `group-001588-dcbb47527aed`
Grouped report: `Docs/researches/groups/group-001588-dcbb47527aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.c`
- **Purpose:** Implements Vega10 BACO enter/exit sequencing by programming register script tables and coordinating with the SMU.
- **Important symbols/configuration:** `pre_baco_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, and `clean_baco_tbl` are static command arrays of `soc15_baco_cmd_entry`. They encode ordered register operations such as `CMD_READMODIFYWRITE`, `CMD_WAITFOR`, `CMD_WRITE`, and `CMD_DELAY_MS` against `NBIF` and `THM` registers like `mmBACO_CNTL`, `mmTHM_BACO_CNTL`, and BIOS scratch registers.
- **Dependencies:** Uses SOC15 register macros (`SOC15_REG_ENTRY`), SMU messaging (`smum_send_msg_to_smc`, `PPSMC_MSG_EnterBaco`), BACO helpers (`smu9_baco_get_state`, `soc15_baco_program_registers`), and kernel sleep (`msleep`).
- **Integration role:** `vega10_baco_set_state` is the hwmgr-facing callback later installed by `vega10_hwmgr.c`; it is the ASIC-specific implementation behind powerplay BACO transitions.
- **Risks:** Return-value logic is non-obvious: success is implied when helper calls return nonzero in several branches, and the function falls back to `-EINVAL` otherwise. That makes the helper contract critical. Sequence timing is also hardware-sensitive, especially the explicit `msleep(20)` and table delays.
- **Study notes:** Read this together with the generic SOC15 BACO executor to understand the command-table semantics; the core logic here is mostly declarative sequencing rather than policy.
