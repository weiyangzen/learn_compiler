# Research: sources/bpf-next/drivers/s390/block/dasd_3990_erp.c

Source group: `group-003151-74af66305604`
Grouped report: `Docs/researches/groups/group-003151-74af66305604_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_3990_erp.c`

Purpose: 3990-class DASD error recovery procedure engine for s390 block I/O. It inspects 24-byte and 32-byte sense data, builds ERP chains (`struct dasd_ccw_req` linked via `refers`), retries on alternate paths, blocks queues, issues recovery CCWs such as DCTL, and decides when a request is permanently failed.

Important symbols/configuration:
- `struct DCTL_data`: packed payload for `CCW_CMD_DCTL`; used by `dasd_3990_erp_DCTL`.
- Core helpers: `dasd_3990_erp_cleanup`, `dasd_3990_erp_block_queue`, `dasd_3990_erp_alternate_path`, `dasd_3990_erp_add_erp`, `dasd_3990_erp_inspect`, `dasd_3990_erp_action`.
- 24-byte handlers: `dasd_3990_erp_com_rej`, `_int_req`, `_equip_check`, `_data_check`, `_env_data`, `_no_rec`, `_file_prot`, plus actions `_1`, `_4`, `_5`.
- 32-byte handlers: `_action_10_32`, `_action_1B_32`, `dasd_3990_update_1B`, compound handlers `_compound_retry/_path/_code/_config`.
- Path error accounting: `dasd_3990_erp_account_error` and `_disable_path` use `path_thrhld`, `path_interval`, `DASD_FEATURE_PATH_AUTODISABLE`.

Dependencies:
- Internal DASD core via `dasd_int.h` / `dasd_eckd.h`.
- CCW/sense/IRB data structures, `get_ccwdev_lock`, `ccw_device_get_path_mask`, `scsw_*`, `virt_to_dma32/64`.
- Alias/PAV integration through `dasd_alias_remove_device`, `dasd_reload_device`, `dasd_eckd_reset_ccw_to_base_io`.
- EER integration through `dasd_eer_write`.

Integration role:
- This is the central policy layer between low-level I/O completion/sense data and the higher DASD queue engine.
- `dasd_3990_erp_action()` is the public entry: it recognizes repeated failures, reuses existing ERP nodes when errors match, appends new ERP nodes otherwise, and enqueues the ERP request ahead of the failed CQR.
- It also preserves path affinity for `DASD_CQR_VERIFY_PATH` work and can reroute alias-originated failures onto the base device.

Risks:
- Sense decoding is heavily byte/bit positional (`sense[25]`, `sense[27]`, etc.); maintenance errors here can silently change recovery behavior.
- Some failures call `panic()` on recovered-but-possibly-corrupt data (`dasd_3990_erp_data_check`, 32-byte action `0x1C`), so this file contains explicit kernel-fatal paths.
- Several recovery branches rely on stateful `function` pointer comparisons; wrong reuse of ERP nodes can alter follow-on handling.
- Queue blocking and delayed retry paths must align with timer/device stop-bit behavior; subtle races are possible around queue state and interrupts.
- `dasd_3990_erp_EOC` has an explicit “BUG” comment noting action 7 is unimplemented.

Study notes:
- Read this as a state machine encoded in `erp->function`, `erp->status`, `erp->retries`, and `erp->lpm`.
- The two main classification splits are: alias vs base recovery, then no-sense/control-check vs 24-byte sense vs 32-byte sense.
- `dasd_3990_erp_error_match()` explains how repeated failures are collapsed into an existing ERP flow.
- `dasd_3990_erp_action_1B_32` is the most ABI-sensitive path: it rebuilds DE/LO/TIC CCWs from sense bytes and original channel program state.
