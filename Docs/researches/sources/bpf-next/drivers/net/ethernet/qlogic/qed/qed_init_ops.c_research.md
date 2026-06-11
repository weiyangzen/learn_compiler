# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_ops.c

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_ops.c`
- Purpose: executes firmware-provided initialization scripts and runtime arrays, including decompression/pattern expansion, conditional phase/mode handling, DMAE-assisted wide-bus writes, polling commands, and initial GTT/firmware-data setup.
- Important symbols: `pxp_global_win`, `iro_arr`, `qed_init_iro_array`, `qed_init_store_rt_reg`, `qed_init_rt`, `qed_init_alloc/free`, `qed_init_cmd_wr`, `qed_init_cmd_rd`, `qed_init_cmd_cb`, `qed_init_cmd_mode_match`, `qed_init_run`, `qed_gtt_init`, `qed_init_fw_data`.
- Configuration/constants: `QED_INIT_MAX_POLL_COUNT`, `QED_INIT_POLL_PERIOD_US`; DMAE is disabled during `PHASE_ENGINE` until the `DMAE_READY_CB` callback passes sanity; runtime array bounds are guarded by `RUNTIME_ARRAY_SIZE`.
- Dependencies: depends on firmware binary layout types/macros from `qed_hsi.h`; uses `qed_dmae_host2grc`, `qed_wr`, `qed_rd`; requires parsed `cdev->fw_data`.
- Integration role: this is the firmware-init interpreter for the device. Higher-level setup code prepares runtime values, then `qed_init_run()` replays init ops into hardware in phase/mode-aware order.
- Risks: runtime valid bits are cleared as init progresses, so repeated calls without repopulating runtime state can behave differently; the mode-expression evaluator is recursive and trusts firmware tree correctness; wide-bus writes hard-fail if DMAE is required but unavailable.
- Study notes: the critical path is `qed_init_fw_data()` parsing the firmware blob, then `qed_init_run()` iterating `init_ops`. The file is mostly an interpreter for encoded init commands, not hand-authored register policy.
