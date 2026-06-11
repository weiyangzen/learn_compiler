# Research: sources/bpf-next/drivers/target/target_core_pr.c

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_pr.c`
Implements reservation enforcement for target core: legacy SPC-2 `RESERVE/RELEASE` plus SPC-3/4 persistent reservations (`PRIN`/`PROUT`), including APTPL persistence and backend passthrough hooks.

Important symbols are the registration/reservation helpers around `struct t10_pr_registration` and `struct t10_reservation`: `target_scsi2_reservation_*`, `target_scsi3_emulate_pr_in/out`, `target_check_reservation`, `core_scsi3_locate_pr_reg`, `__core_scsi3_add_registration`, `__core_scsi3_free_registration`, `core_scsi3_emulate_pro_*`, and APTPL helpers such as `core_scsi3_update_and_write_aptpl`. `enum register_type` and `enum preempt_type` encode SPC service-action variants; `pr_transport_id_holder` is the staging structure for `SPEC_I_PT`.

Dependencies are heavy on target core internals and fabric hooks: `target_nacl_find_deve`, `target_parse_pr_out_transport_id`, `core_get_se_deve_from_rtpi`, configfs dependency helpers, UA generation, and backend passthrough via `exec_cmd_ops->execute_pr_in/execute_pr_out`. Synchronization relies on `dev_reservation_lock`, `registration_lock`, `aptpl_reg_lock`, RCU lookups, `kref`, and the `pr_res_holders` atomic.

Integration role: this is the reservation policy engine used by frontends before normal CDB execution (`target_check_reservation`) and for explicit PR commands. It also serializes persistent state to `db_root/pr/aptpl_<unit_serial>` so registrations can be rehydrated when ACL/LUN objects reappear.

Risks: very stateful code with mixed spinlocks, RCU, atomics, and configfs dependency refs; `__core_scsi3_free_registration()` busy-waits on `pr_res_holders`; `SPEC_I_PT` and `ALL_TG_PT` flows have long error paths with many ref/releases; APTPL writes are synchronous file I/O from kernel code. Visible study hotspot: `core_scsi3_emulate_pro_register_and_move()` assigns `scope = pr_res_holder->pr_res_type` and later writes `pr_reg->pr_res_scope = scope`, which looks suspicious for scope propagation.

Study notes: trace by service action rather than top-to-bottom. A useful path set is `target_scsi3_emulate_pr_out` -> one `core_scsi3_emulate_pro_*` handler -> registration mutation -> APTPL update, plus `target_check_reservation` -> `target_scsi3_pr_reservation_check` -> `core_scsi3_pr_seq_non_holder` for fast-path access control.
