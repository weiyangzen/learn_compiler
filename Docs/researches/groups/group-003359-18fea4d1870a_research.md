## `sources/bpf-next/drivers/target/target_core_spc.c`
- Purpose: SPC/SBC-facing emulation layer for common SCSI control commands in target core. It parses selected CDBs (`spc_parse_cdb()`), builds INQUIRY/VPD/MODE SENSE/REQUEST SENSE/REPORT LUNS responses, and advertises supported opcodes for REPORT SUPPORTED OPERATION CODES.
- Important symbols/configuration:
  - INQUIRY/VPD: `spc_emulate_inquiry_std()`, `spc_emulate_evpd_*()`, `evpd_handlers[]`.
  - MODE SENSE/SELECT: `modesense_handlers[]`, `spc_emulate_modesense()`, `spc_emulate_modeselect()`.
  - REPORT SUPPORTED OPERATION CODES: large `target_opcode_descriptor` table in `tcm_supported_opcodes[]`, plus enable predicates like `tcm_is_unmap_enabled()`, `tcm_is_pr_enabled()`, `spc_rsoc_enabled()`.
  - ALUA / PI / thin provisioning / atomic-write capability bits are derived from `se_device.dev_attrib`, `se_session.sup_prot_ops`, `lun->lun_tg_pt_gp`, and `tpg->proto_id`.
- Dependencies:
  - Heavy use of transport helpers (`transport_kmap_data_sg()`, `target_complete_cmd_with_length()`), ALUA (`target_emulate_report_target_port_groups`, target port groups), PR/XCOPY entry points, and backend `transport` ops such as `get_device_type()`, `get_blocks()`, `get_io_min()`, `get_io_opt()`.
  - Uses RCU for `lun->lun_tg_pt_gp` and locks for ALUA LU group and LBA map reads.
- Integration role: this file is the control-plane protocol surface between frontend fabrics and backend device attributes. `spc_parse_cdb()` wires opcodes to executor callbacks and computes expected transfer sizes; the various emulation helpers materialize standards-compliant metadata from live target-core state.
- Risks:
  - Buffer shaping is manual and offset-heavy, especially VPD 0x83 and RSOC encoding; regressions here are easy if descriptor lengths or padding rules change.
  - Feature advertisement is conditional in many places; mismatches between reported support and actual backend/fabric capability would be protocol-visible.
  - `MODE SELECT` validation is strict byte-for-byte against emulated pages, so any future writable mode-page support will need explicit changes.
- Study notes:
  - Start with `spc_parse_cdb()` to see which SPC opcodes are handled locally versus delegated.
  - Then trace `spc_emulate_inquiry()` and `spc_emulate_report_supp_op_codes()`; they expose most of the target capability model.
  - The opcode descriptor table is also a compact inventory of what target-core intends to advertise.

## `sources/bpf-next/drivers/target/target_core_stat.c`
- Purpose: exposes target-core statistics through ConfigFS groups and read-only attributes for devices, target devices, logical units, ports, transports, authorized initiators, and attached initiator ports.
- Important symbols/configuration:
  - Group setup entry points: `target_stat_setup_dev_default_groups()`, `target_stat_setup_port_default_groups()`, `target_stat_setup_mappedlun_default_groups()`.
  - Object resolvers: `to_stat_dev()`, `to_stat_port()`, `auth_to_lacl()`, `iport_to_lacl()`.
  - Macro-generated per-CPU counters: `per_cpu_stat_snprintf`, `lu_show_per_cpu_stat`, `tgt_port_show_per_cpu_stat`, `auth_show_per_cpu_stat`.
  - Several MIB-like constants are hardcoded: `SCSI_LU_INDEX`, `LU_COUNT`, `INITIAL_JIFFIES`.
- Dependencies:
  - ConfigFS attribute/type machinery (`CONFIGFS_ATTR_RO`, `config_group_init_type_name`, `configfs_add_default_group`).
  - Per-CPU stats embedded in `se_device`, `se_lun`, and `se_dev_entry`.
  - RCU lookups for `lun->lun_se_dev` and `target_nacl_find_deve()`, plus `nacl_sess_lock` for session-derived fields.
- Integration role: read-only observability layer over existing target-core objects. It does not mutate device/session state; it formats counters, identifiers, and status strings into ConfigFS-visible files.
- Risks:
  - Many values are placeholders or fixed conventions (`FIXME` fields, `LU_COUNT == 1`, some row-status strings), so consumers should not over-assume standards completeness.
  - Mixed locking styles matter: some fields are protected by RCU, some by spinlocks, some are read locklessly from atomics/per-CPU areas.
  - String composition uses target/fabric identifiers directly; format stability is an interface concern.
- Study notes:
  - The file is mostly repetitive accessors; focus on the three setup functions and the per-CPU-stat macros first.
  - The most informative attributes are command/data counters and the mappings from ConfigFS groups to core objects.

## `sources/bpf-next/drivers/target/target_core_tmr.c`
- Purpose: implements task management request infrastructure, especially allocation/release of `se_tmr_req`, `ABORT TASK`, and `LUN RESET` / preempt-and-abort draining logic.
- Important symbols/configuration:
  - Lifecycle: `core_tmr_alloc_req()`, `core_tmr_release_req()`.
  - Abort path: `core_tmr_abort_task()`, `__target_check_io_state()`.
  - Reset path: `core_tmr_drain_tmr_list()`, `core_tmr_drain_state_list()`, `core_tmr_lun_reset()`.
  - Filtering for PR preempt-and-abort uses `target_check_cdb_and_preempt()` against registration abort lists.
- Dependencies:
  - Device queue state lists (`dev->queues[i].state_list`), TMR list (`dev->dev_tmr_list`), session command lock, and backend `tmr_notify()` callback.
  - Reservation and ALUA headers are included because reset/preempt interacts with PR state and LUN-wide semantics.
- Integration role: central abort/reset execution used by transport-layer TMR dispatch. It marks commands aborted, optionally sets `CMD_T_TAS`, moves them off active lists, waits for references to drain, and clears SPC-2 reservations on plain LUN reset.
- Risks:
  - Correctness depends on delicate ordering between queue locks, `sess_cmd_lock`, command krefs, and state flags.
  - `LUN RESET` serializes with `lun_reset_mutex`; without that, overlapping resets could miss commands.
  - Behavior differs depending on TAS, caller session, and preempt list membership; protocol-visible abort completion semantics live here.
- Study notes:
  - Read `__target_check_io_state()` first; it is the key state transition gate.
  - Then compare `core_tmr_abort_task()` versus `core_tmr_lun_reset()` to understand single-command abort versus whole-LUN drain behavior.

## `sources/bpf-next/drivers/target/target_core_tpg.c`
- Purpose: generic target portal group management: node ACL lookup/allocation, dynamic demo-mode ACL creation, session shutdown triggers, TPG registration, RTPI allocation, and LUN add/remove within a portal group.
- Important symbols/configuration:
  - ACL path: `core_tpg_get_initiator_node_acl()`, `core_tpg_check_initiator_node_acl()`, `core_tpg_add_initiator_node_acl()`, `core_tpg_del_initiator_node_acl()`.
  - Dynamic ACL/device exposure: `core_tpg_add_node_to_devs()`, `target_alloc_node_acl()`, `target_shutdown_sessions()`.
  - Portal group lifecycle: `core_tpg_register()`, `core_tpg_deregister()`, `target_tpg_enable()`, `target_tpg_disable()`, RTPI helpers using `tpg_xa`.
  - LUN lifecycle: `core_tpg_alloc_lun()`, `core_tpg_add_lun()`, `core_tpg_remove_lun()`.
- Dependencies:
  - Fabric ops on `se_tpg_tfo` drive demo-mode policy, queue depth defaults, WWN/tag lookup, TPG enable/disable, and node attribute defaults.
  - Uses xarray for RTPI allocation, RCU for `lun_se_dev`, percpu refs for LUN lifetime, and ALUA attach/detach hooks.
- Integration role: this is the main object-graph assembly layer for exposing devices through a fabric endpoint. It links `se_portal_group`, `se_node_acl`, `se_lun`, and `se_device`, and installs the virtual LUN0 during TPG registration.
- Risks:
  - Dynamic ACL semantics are subtle: extra krefs, `dynamic_stop`, and demo-mode cache policy must line up with session teardown.
  - LUN removal depends on `transport_clear_lun_ref()` and RCU/list sequencing; mistakes here would be use-after-free prone.
  - RTPI registration differs for manual versus auto assignment and is only erased when `enabled`.
- Study notes:
  - Start at `core_tpg_register()` for TPG object initialization.
  - Then follow ACL creation paths and finally `core_tpg_add_lun()`/`core_tpg_remove_lun()` for export/unexport behavior.

## `sources/bpf-next/drivers/target/target_core_transport.c`
- Purpose: core transport engine for command/session lifetime, submission/completion workqueues, memory/SGL handling, sense translation, queue-full retry handling, TMR dispatch, session registration, and shutdown coordination.
- Important symbols/configuration:
  - Global infrastructure: kmem caches (`se_sess_cache`, `se_ua_cache`, PR/ALUA caches), workqueues (`target_completion_wq`, `target_submission_wq`), MIB index allocator.
  - Session/command setup: `transport_alloc_session*()`, `target_setup_session()`, `target_init_cmd()`, `target_submit_prep()`, `target_submit()`.
  - Command execution/completion: `transport_generic_new_cmd()`, `target_execute_cmd()`, `__target_execute_cmd()`, `target_complete_cmd_with_sense()`, `target_complete_ok_work()`, `transport_generic_request_failure()`.
  - Lifetime/refcount control: `target_get_sess_cmd()`, `target_put_sess_cmd()`, `transport_wait_for_tasks()`, `target_stop_cmd_counter()`, `target_wait_for_cmds()`, `transport_clear_lun_ref()`.
  - Queue-full / retry and task-attribute scheduling: `transport_handle_queue_full()`, `target_qf_do_work()`, `target_handle_task_attr()`, `target_do_delayed_work()`.
- Dependencies:
  - Calls deep into ALUA, PR, UA, SBC DIF helpers, backend `transport` ops, and frontend fabric `se_tfo` callbacks (`queue_status`, `queue_data_in`, `write_pending`, `release_cmd`, `check_stop_free`, `queue_tm_rsp`).
  - Uses percpu refs, workqueues, scatterlists, vmap/kmap, sbitmap queues, tracepoints, and many target-core internal flags/states.
- Integration role: this is the central execution/runtime layer tying fabrics, sessions, LUNs, devices, and backend transports together. Almost every command passes through this file for initialization, size checks, memory binding, execution, completion, and teardown.
- Risks:
  - Concurrency complexity is high: command state bits, krefs, percpu refs, delayed task-attribute barriers, queue-full retries, and abort paths all interleave.
  - Error semantics are protocol-visible; `sense_reason_t` translation and overflow/underflow handling define initiator-facing behavior.
  - Memory ownership varies by flag (`SCF_PASSTHROUGH_*`, bidi, COMPARE_AND_WRITE), so leaks/double-frees are easy regression points.
- Study notes:
  - Best reading order: session setup, `target_init_cmd()`/`target_submit_prep()`, `transport_generic_new_cmd()`, `target_execute_cmd()`, completion paths, then shutdown/refcount helpers.
  - The `sense_detail_table` is the authoritative mapping from internal errors to SCSI sense.
  - `transport_wait_for_tasks()` and `target_handle_abort()` are critical for understanding teardown correctness.

## `sources/bpf-next/drivers/target/target_core_ua.c`
- Purpose: SPC-3 Unit Attention management per initiator/LUN mapping, including allocation, prioritization, dequeue-on-check-condition, and special REQUEST SENSE clearing behavior.
- Important symbols/configuration:
  - Fast-path check: `target_scsi3_ua_check()` suppresses UA reporting for `INQUIRY`, `REPORT_LUNS`, and `REQUEST_SENSE`.
  - Allocation and release: `core_scsi3_ua_allocate()`, `target_ua_allocate_lun()`, `core_scsi3_ua_release_all()`.
  - Consumption paths: `core_scsi3_ua_for_check_condition()` and `core_scsi3_ua_clear_for_request_sense()`.
  - UA interlock behavior depends on `dev->dev_attrib.emulate_ua_intlck_ctrl`.
- Dependencies:
  - Uses `se_ua_cache` from transport initialization, `target_nacl_find_deve()` for mapped-LUN lookup, per-device-entry `ua_list` plus `ua_lock`, and fabric-visible CDB opcode checks.
- Integration role: bridges internal events into standards-visible UNIT ATTENTION delivery. Other subsystems allocate UAs; this file decides when they block command execution and how they are cleared or preserved.
- Risks:
  - Ordering semantics matter: `core_scsi3_ua_allocate()` tries to preserve SPC priority among ASC/ASCQ families, so changes here affect externally observed UA ordering.
  - There is mixed RCU and spinlock use around `deve` and `ua_list`; list lifetime assumptions are important.
  - REQUEST SENSE explicitly clears all pending UAs after returning the first one.
- Study notes:
  - Read `target_scsi3_ua_check()` and `core_scsi3_ua_for_check_condition()` together; they define when UA becomes a CHECK CONDITION versus when it is bypassed.

## `sources/bpf-next/drivers/target/target_core_ua.h`
- Purpose: small UA interface header exporting ASC/ASCQ constants, the `se_ua_cache` declaration, and function prototypes used by the rest of target core.
- Important symbols/configuration:
  - Defines ASCQ constants for 0x29, 0x2A, 0x2C, and 0x3F families, e.g. `ASCQ_29H_BUS_DEVICE_RESET_FUNCTION_OCCURRED`, `ASCQ_2AH_ASYMMETRIC_ACCESS_STATE_CHANGED`, `ASCQ_3FH_REPORTED_LUNS_DATA_HAS_CHANGED`.
  - Declares the main UA entry points: `target_scsi3_ua_check()`, `core_scsi3_ua_allocate()`, `target_ua_allocate_lun()`, `core_scsi3_ua_for_check_condition()`, `core_scsi3_ua_clear_for_request_sense()`.
- Dependencies: includes `target_core_base.h`; consumers also rely on `se_ua_cache` being initialized by transport code.
- Integration role: shared contract between UA implementation and callers in transport/ALUA/PR/TPG/SPC paths that need to create or consume UNIT ATTENTION conditions.
- Risks/study notes:
  - Several macro names preserve legacy misspelling (`OCCURED`), so search by semantic meaning as well as exact spelling.
  - This header is the quick reference for which UA reasons are explicitly named in this subset.
