## `sources/bpf-next/drivers/target/iscsi/iscsi_target_parameters.c`
- Purpose: owns iSCSI login/text key negotiation: socket I/O wrappers (`iscsi_login_rx_data`, `iscsi_login_tx_data`), default parameter table creation, text key decode/encode, negotiated-value validation, and projection of negotiated values into `iscsi_conn_ops` / `iscsi_sess_ops`.
- Important symbols/config: `iscsi_set_default_param` maps `TYPERANGE_*` to runtime `TYPE_*`; `iscsi_create_default_params` seeds the full RFC-style key set plus iSER keys; `iscsi_set_keys_to_negotiate` and `iscsi_set_keys_irrelevant_for_discovery` drive per-session state bits (`PSTATE_*`) based on normal vs discovery login and `iser`.
- Dependencies/integration/risk/study: depends heavily on macros and constants from [`iscsi_target_parameters.h`](#sourcesbpf-nextdriverstargetiscsiiscsi_target_parametersh), transport I/O via `rx_data`/`tx_data`, and `struct iscsit_conn` state; parsing mutates the input copy in place (`=` and `,` separators), error handling is mostly `-1`, and several branches special-case initiator quirks (`keys_workaround`, MXDSL/MRDSL rewriting), so study state transitions around proposer/acceptor roles and `MAXRECVDATASEGMENTLENGTH` carefully.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_parameters.h`
- Purpose: shared ABI-like header for iSCSI negotiation code, defining parameter structures (`iscsi_param`, `iscsi_extra_response`), string constants, initial defaults, type/scope/sender/range/state flags, and function prototypes.
- Important symbols/config: protocol key names (`AUTHMETHOD`, `MAXRECVDATASEGMENTLENGTH`, `RDMAEXTENSIONS`, etc.), default values (`INITIAL_*`), and macro families for interpreting parameter metadata and state (`IS_TYPE_*`, `IS_TYPERANGE_*`, `IS_PSTATE_*`, `SET_PSTATE_*`).
- Dependencies/integration/risk/study: includes `<scsi/iscsi_proto.h>` for limits like `KEY_MAXLEN`; this header is the central contract for negotiation logic, ConfigFS/stat code using `NONE`, and TPG setup code updating `AuthMethod`; risks are semantic drift if string constants or state bits change, because most `.c` files compare by literal key name instead of enums.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_seq_pdu_list.c`
- Purpose: builds per-command sequence/PDU metadata when `DataSequenceInOrder=No` or `DataPDUInOrder=No`, including ordered/random send-order assignment and lookup helpers used during recovery and data movement.
- Important symbols/config: `iscsit_build_pdu_and_seq_lists` is the public entry point; `iscsit_determine_counts_for_list` sizes arrays from `FirstBurstLength`, `MaxBurstLength`, immediate/unsolicited write settings, and `Max{Recv,Xmit}DataSegmentLength`; `iscsit_do_build_pdu_and_seq_lists` fills `iscsi_seq` / `iscsi_pdu` arrays and optionally randomizes order via `RANDOM_*` flags.
- Dependencies/integration/risk/study: depends on session ops, node attributes, and types from [`iscsi_target_seq_pdu_list.h`](#sourcesbpf-nextdriverstargetiscsiiscsi_target_seq_pdu_listh); read/write direction selects different MDSL fields and randomization flags; risks are off-by-one and state-coupling bugs in the `offset`/`burstlength`/`seq_no` loops, especially around immediate+unsolicited transitions and later TASK_REASSIGN recovery that assumes these arrays are correct.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_seq_pdu_list.h`
- Purpose: declares the internal data model for out-of-order iSCSI data handling: `iscsi_pdu`, `iscsi_seq`, and `iscsi_build_list`, plus related constants and helper prototypes.
- Important symbols/config: list-type constants (`PDULIST_*`, `PDUTYPE_*`, `SEQTYPE_*`), PDU receive state constants, randomization flags (`RANDOM_DATAIN_*`, `RANDOM_R2T_OFFSETS`), and per-entry fields like `seq_send_order`, `pdu_send_order`, `orig_offset`, `xfer_len`.
- Dependencies/integration/risk/study: included by recovery/util paths and sequence builder code; the structs are cacheline-aligned and function as runtime bookkeeping, not wire format; the main study point is how `seq_no`, `pdu_start`, and send-order fields are later consumed by TASK_REASSIGN and DataIN/DataOUT resend logic.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_stat.c`
- Purpose: exposes iSCSI target/session/login/logout/error statistics through ConfigFS read-only attributes backed by target/session state.
- Important symbols/config: repeated `CONFIGFS_ATTR_RO` tables for instance stats, session-failure stats, target-attribute/login/logout stats, and per-session counters; helper `container_of` accessors recover `iscsi_tiqn` or `iscsi_node_acl` from config groups.
- Dependencies/integration/risk/study: depends on ConfigFS, `iscsi_target_core.h`, and stats fields maintained elsewhere (`login_stats`, `sess_err_stats`, per-session atomics); locking is mixed (`spin_lock`, `spin_lock_bh`, no lock for some logout counters), so concurrency assumptions matter; study how displayed values map back to update sites such as login failure collection and connection timeout paths.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tmr.c`
- Purpose: implements iSCSI task management request handling, especially `ABORT_TASK`, warm/cold reset authorization, and ERL=2 `TASK_REASSIGN` connection recovery.
- Important symbols/config: `iscsit_tmr_abort_task` validates `RefTaskTag`/`RefCmdSN`; `iscsit_tmr_task_reassign` validates ERL, recovery ownership, segment length compatibility, and LUN; `iscsit_check_task_reassign_expdatasn` plus `iscsit_task_reassign_prepare_*` / `*_complete_*` adjust command/R2T/DataIN state before and after reassignment.
- Dependencies/integration/risk/study: tightly coupled to command lists, sequence/PDU bookkeeping, R2T tracking, transport execution, and session recovery lists from util/ERL code; risks are subtle correctness bugs in recovery counters (`r2t_offset`, `write_data_done`, `seq_send_order`, `acked_data_sn`) and differing behavior across `DataSequenceInOrder` / `DataPDUInOrder` combinations; this file is worth reading together with sequence-list and util queue code.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tmr.h`
- Purpose: small public header for the TMR implementation.
- Important symbols/config: prototypes for abort/reset/TASK_REASSIGN handling and post-processing (`iscsit_tmr_post_handler`, `iscsit_check_task_reassign_expdatasn`).
- Dependencies/integration/risk/study: deliberately minimal; the interesting behavior lives in the `.c` file, but this header marks the cross-file API surface used by login/command execution paths.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tpg.c`
- Purpose: manages iSCSI Target Portal Groups: allocation, activation/deactivation, discovery TPG setup, network portal attach/detach, and mutable TPG attributes.
- Important symbols/config: `iscsit_load_discovery_tpg` creates the special discovery TPG and relaxes `AuthMethod` to `"CHAP,None"`; `iscsit_tpg_add_portal_group` / `iscsit_tpg_enable_portal_group` build normal TPGs and enforce authentication policy; `iscsit_tpg_add_network_portal` / `iscsit_tpg_del_network_portal` manage `iscsi_np` references and parent/child transport variants.
- Dependencies/integration/risk/study: integrates with target core registration, login-thread reset helpers, parameter negotiation defaults, and node attributes; locking spans mutexes, spinlocks, krefs, and completion-based teardown; risks include state rollback gaps on failure paths and string-based `AuthMethod` rewriting in `iscsit_ta_authentication`, which edits comma-separated values manually.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_tpg.h`
- Purpose: public header for portal-group lifecycle, network portal management, and per-TPG attribute setters.
- Important symbols/config: prototypes for discovery TPG setup, portal-group enable/disable, `iscsit_tpg_get_node_attrib`, and attribute mutators such as `iscsit_ta_authentication`, `iscsit_ta_default_erl`, `iscsit_ta_login_keys_workaround`.
- Dependencies/integration/risk/study: acts as the outward-facing control plane for TPG code; useful as an index of configurable TPG knobs even though the value validation lives in the `.c` file.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_transport.c`
- Purpose: transport-plugin registry for iSCSI target backends.
- Important symbols/config: global `g_transport_list`, `transport_mutex`, and four operations: `iscsit_get_transport`, `iscsit_put_transport`, `iscsit_register_transport`, `iscsit_unregister_transport`.
- Dependencies/integration/risk/study: depends on module refcounting (`try_module_get`/`module_put`) and list membership of `struct iscsit_transport`; integration role is simple but central because connection code must acquire a transport implementation by type; risk is limited to registry lifetime discipline and assuming `owner` is always valid in `put`.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_util.c`
- Purpose: large shared utility layer for iSCSI command/R2T queueing, session/connection refcount-style usage tracking, timers (NOP-IN/login), socket send/recv helpers, login-stat accounting, and command sequencing by CmdSN.
- Important symbols/config: R2T helpers (`iscsit_add_r2t_to_list`, `iscsit_get_holder_for_r2tsn`), command allocation/freeing (`iscsit_allocate_cmd`, `iscsit_free_cmd`), queue APIs for immediate/response work, `iscsit_sequence_cmd` with `CmdSN` ordering, timer handlers for NOP and login timeouts, and low-level `rx_data` / `tx_data`.
- Dependencies/integration/risk/study: this is glue across almost the entire iSCSI target stack and relies on caches, work queues, timers, connection/session locks, target-core tag allocation, and transport callbacks; risks are concurrency-heavy: queue count accounting, double cleanup paths in `iscsit_free_cmd`, timer-stop races, and the unusual lock drop/reacquire inside `iscsit_add_r2t_to_list`; study it alongside command lifecycle and recovery code.

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_util.h`
- Purpose: declaration header for the broad iSCSI utility API.
- Important symbols/config: exports command/R2T lookup helpers, queue operations, timer entry points, login response/stat helpers, and raw `rx_data`/`tx_data`; also defines `MARKER_SIZE`.
- Dependencies/integration/risk/study: this header maps the util module’s cross-cutting surface area; the breadth of prototypes is a clue that `iscsi_target_util.c` is a high-fan-in dependency and likely a hotspot for lifecycle coupling.

## `sources/bpf-next/drivers/target/loopback/Kconfig`
- Purpose: Kconfig entry for the loopback target fabric.
- Important symbols/config: `config LOOPBACK_TARGET`, `tristate`, depends on `SCSI`, module help text says the module is a virtual SAS target / Linux SCSI loopback fabric.
- Dependencies/integration/risk/study: build-time gate only; notable that runtime code in `tcm_loop.c` also supports FCP and iSCSI protocol IDs, while the prompt text markets it primarily as SAS loopback.

## `sources/bpf-next/drivers/target/loopback/Makefile`
- Purpose: build rule for the loopback fabric.
- Important symbols/config: `obj-$(CONFIG_LOOPBACK_TARGET) += tcm_loop.o`.
- Dependencies/integration/risk/study: single-object module; no special flags or split objects, so all loopback functionality is compiled from `tcm_loop.c`.

## `sources/bpf-next/drivers/target/loopback/tcm_loop.c`
- Purpose: implements the loopback fabric module that presents target-core objects as local SCSI devices through a synthetic bus/HBA/TPG/session model and ConfigFS fabric ops.
- Important symbols/config: `tcm_loop_queuecommand` maps incoming `scsi_cmnd` into `se_cmd` submission; `tcm_loop_issue_tmr` and EH handlers bridge SCSI error handling to target-core TMRs; ConfigFS plumbing (`tcm_loop_make_scsi_hba`, `tcm_loop_make_naa_tpg`, nexus store/show handlers, transport status handlers) creates/removes emulated HBAs and target ports; `loop_ops` registers the target fabric contract.
- Dependencies/integration/risk/study: depends on SCSI midlayer, blk-mq, ConfigFS, and target-core fabric/session APIs; module params (`nr_hw_queues`, `can_queue`, `cmd_per_lun`) shape host behavior; risks are mostly lifecycle/concurrency related, especially around reset handling, async completion work flushing in `tcm_loop_target_reset`, and the many ConfigFS mutation paths that alter live HBA/TPG/nexus state.

## `sources/bpf-next/drivers/target/loopback/tcm_loop.h`
- Purpose: private data-model header for the loopback fabric.
- Important symbols/config: `tcm_loop_cmd` embeds `struct se_cmd` plus `scsi_cmnd` linkage and TMR completion; `tcm_loop_tpg` tracks transport status, protection mode, port count, and active nexus; `tcm_loop_hba` carries protocol ID, emulated WWN, `Scsi_Host`, and an array of `TL_TPGS_PER_HBA` TPGs.
- Dependencies/integration/risk/study: the embedded-struct layout is central to heavy `container_of` use in `tcm_loop.c`; constants like `TL_WWN_ADDR_LEN` and `TL_TPGS_PER_HBA` define the user-visible config namespace limits.

## `sources/bpf-next/drivers/target/sbp/Kconfig`
- Purpose: Kconfig entry for the FireWire SBP-2 target fabric.
- Important symbols/config: `config SBP_TARGET`, `tristate`, depends on `FIREWIRE`, help text describes exposing SCSI devices over FireWire and names the module `sbp-target`.
- Dependencies/integration/risk/study: build configuration only; no source file body is included here, so this file just establishes the feature gate and module identity.

## `sources/bpf-next/drivers/target/sbp/Makefile`
- Purpose: build rule for the SBP target fabric.
- Important symbols/config: `obj-$(CONFIG_SBP_TARGET) += sbp_target.o`.
- Dependencies/integration/risk/study: straightforward single-object build hook; useful mainly for locating the implementation unit name.
