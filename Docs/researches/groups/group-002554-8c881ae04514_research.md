## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/debugfs.c`
- Purpose: builds the mlx5 `debugfs` tree for device/global state, command stats, page counters, and per-resource inspection for QPs/EQs/CQs/VHCA ID.
- Key symbols: global `mlx5_debugfs_root`; init/cleanup pairs for `qp/eq/cq/pages/cmdif/vhca`; `average_read`, `reset_write`, `slots_read`; per-resource readers `qp_read_field`, `eq_read_field`, `cq_read_field`; generic tree helpers `add_res_tree` / `rem_res_tree`.
- Dependencies/integration: uses Linux `debugfs`, mlx5 command/query helpers (`mlx5_cmd_exec_inout`, `mlx5_core_query_cq`), xarray-backed `dev->cmd.stats`, and resource-private `dbg` pointers stored on `mlx5_core_qp`, `mlx5_eq`, `mlx5_core_cq`.
- Risks/study notes: debugfs is optional and mostly best-effort; many queries allocate and synchronously hit firmware on read; `dbg_read` reconstructs parent `mlx5_rsc_debug` from flexible-array layout, so struct layout assumptions are critical; failures often return zero/empty data rather than hard errors.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/dev.c`
- Purpose: manages mlx5 auxiliary devices (eth, rdma, representors, vnet, dpll, fwctl, multiport) based on build flags, runtime devlink params, and hardware capabilities.
- Key symbols: capability gates such as `mlx5_eth_supported`, `mlx5_vnet_supported`, `mlx5_rdma_supported`, `is_dpll_supported`; device descriptor table `mlx5_adev_devices[]`; lifecycle APIs `mlx5_attach_device`, `mlx5_detach_device`, `mlx5_register_device`, `mlx5_unregister_device`, `mlx5_rescan_drivers_locked`.
- Dependencies/integration: uses `auxiliary_device_*`, `devlink` driverinit params, eswitch/switchdev state, multiport/LAG helpers, and `mlx5_devcom_comp_lock` for serialization across component reconfiguration.
- Risks/study notes: attach/rescan logic mixes support checks, enable checks, and suspend/resume callbacks; order matters because detach walks in reverse and resume reuses existing auxiliary devices; partial add failures are tolerated and logged, so callers must decide whether degraded function is acceptable.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/devlink.c`
- Purpose: implements core devlink operations for mlx5: firmware flashing/info, reload, traps, and a large set of driverinit parameters.
- Key symbols: `mlx5_devlink_ops`; reload paths `mlx5_devlink_reload_down/up`; trap management (`mlx5_devlink_trap_*`, `mlx5_devlink_trap_report`); parameter registration/validation for RoCE, EQ sizes, ETH/RDMA/VNET enablement, hairpin sizes, doorbells, PCIe congestion thresholds, max MACs.
- Dependencies/integration: consumes firmware-reset helpers, eswitch QoS ops, SF manager hooks, `devl_params_register`, trap groups/traps, and `devlink_info_*`/`devlink_fmsg` APIs. Many defaults are derived from hardware caps and `mlx5_dev_is_lightweight()`.
- Risks/study notes: reload path has multiple policy checks (FW reset in progress, multiport slave, lightweight mode, FW activate support) and may warn rather than block on VF presence; parameter registration unwinds manually on error, so ordering is important; trap action changes are vetoable through a blocking notifier chain.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/devlink.h`
- Purpose: shared devlink declarations for mlx5 core.
- Key symbols: resource ID enums, mlx5-private param ID enum extending `DEVLINK_PARAM_GENERIC_ID_MAX`, trap wrapper structs (`mlx5_trap_ctx`, `mlx5_devlink_trap`, `mlx5_devlink_trap_event_ctx`), and function prototypes for trap/devlink allocation/param registration.
- Dependencies/integration: included by code that needs mlx5-specific devlink param IDs or trap bookkeeping; relies on `<net/devlink.h>` and `priv_to_devlink(dev)`.
- Risks/study notes: `mlx5_core_is_eth_enabled()` directly reads driverinit devlink state and returns `false` on read failure, so callers treat missing/uninitialized params as disabled.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/cmd_tracepoint.h`
- Purpose: declares a tracepoint for failed mlx5 firmware commands.
- Key symbols: `TRACE_EVENT(mlx5_cmd)` captures command string/opcode/op_mod plus status, syndrome, and errno, and prints a failure-oriented message.
- Dependencies/integration: uses kernel tracepoint infrastructure; inclusion model expects one C file to define `CREATE_TRACE_POINTS`.
- Risks/study notes: the trace format is designed for failures only; format stability matters for tooling consuming `mlx5_cmd` trace output.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/crdump.c`
- Purpose: enables and collects CR-space dumps through the VSC gateway for device diagnostics.
- Key symbols: `mlx5_crdump_enable/disable`, `mlx5_crdump_collect`, internal `mlx5_crdump_fill`; sentinel `BAD_ACCESS` pre-fills unread data.
- Dependencies/integration: depends on PF/VSC accessibility checks, VSC gateway locking, SW reset semaphore coordination, and `dev->priv.health.crdump_size`.
- Risks/study notes: collection is serialized against SW reset by semaphore use; unsupported space is silently treated as non-fatal during enable; partial reads are treated as invalid dumps.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_rep_tracepoint.h`
- Purpose: tracepoint definition for representor neighbor updates.
- Key symbols: `TRACE_EVENT(mlx5e_rep_neigh_update)` records netdev name, MAC, IPv4/IPv6 destination, and connectivity flag.
- Dependencies/integration: depends on `en_rep.h` types, AF_INET/AF_INET6 address handling, and tracepoint macros.
- Risks/study notes: both IPv4 and IPv6 fields are always present in the trace entry, with IPv4 mapped into IPv6 for printing convenience.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.c`
- Purpose: helper implementation for TC tracepoints, converting flow action IDs into printable strings.
- Key symbols: `put_ids_to_array`, static `FLOWACT2STR` lookup table, `parse_action`.
- Dependencies/integration: paired with `en_tc_tracepoint.h`; uses `trace_seq` APIs and kernel flow action IDs from `NUM_FLOW_ACTIONS`.
- Risks/study notes: unknown action IDs are printed as `UNKNOWN`; trace readability depends on `FLOWACT2STR` staying aligned with kernel flow action enum values.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.h`
- Purpose: tracepoints for TC flower configure/delete/stats and neighbor-used updates.
- Key symbols: event class `mlx5e_flower_template`, concrete events `mlx5e_configure_flower`, `mlx5e_delete_flower`, `mlx5e_stats_flower`, and `mlx5e_tc_update_neigh_used_value`.
- Dependencies/integration: depends on `net/flow_offload.h`, `en_rep.h`, and the helpers from `en_tc_tracepoint.c` via `__parse_action`.
- Risks/study notes: dynamic action ID arrays are copied from `f->rule`; null-rule cases are handled explicitly, printing `NULL` actions instead of dereferencing.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.c`
- Purpose: helper-side formatting for flow steering tracepoints, turning match criteria and destinations into human-readable trace strings.
- Key symbols: mask/value extraction macros; `parse_fs_hdrs` for outer/misc/inner headers; `parse_fs_dst` for destination decoding; `EXPORT_TRACEPOINT_SYMBOL(...)` for FS events.
- Dependencies/integration: relies heavily on mlx5 IFC access macros (`MLX5_GET`, `MLX5_ADDR_OF`) and flow-destination enums; consumed by `fs_tracepoint.h` trace definitions.
- Risks/study notes: formatting only prints fields whose mask bits are set; IPv6 printing requires full-one masks; destination switch has no explicit default branch, so unsupported types yield empty strings.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.h`
- Purpose: tracepoint definitions for flow table/group/FTE/rule lifecycle in mlx5 flow steering.
- Key symbols: events `mlx5_fs_add_ft`, `mlx5_fs_del_ft`, `mlx5_fs_add_fg`, `mlx5_fs_del_fg`, `mlx5_fs_set_fte`, `mlx5_fs_del_fte`, `mlx5_fs_add_rule`, `mlx5_fs_del_rule`; `ACTION_FLAGS` translates firmware action bits.
- Dependencies/integration: depends on `../fs_core.h`, helper printers from `fs_tracepoint.c`, and many internal flow steering structs.
- Risks/study notes: trace payloads copy sizable match arrays into entries; event content is rich enough for postmortem rule reconstruction, but correctness depends on struct field layouts matching IFC expectations.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer.c`
- Purpose: full firmware tracer implementation: capability query, ownership negotiation, trace buffer/mkey setup, strings DB loading, event parsing, tracepoint emission, saved-trace export, and reload/recovery handling.
- Key symbols: capability/setup path (`mlx5_query_mtrc_caps`, `mlx5_fw_tracer_create_log_buf`, `mlx5_fw_tracer_create_mkey`, `mlx5_fw_tracer_start`); parsing path (`poll_trace`, `mlx5_tracer_handle_*`, `mlx5_fw_tracer_handle_traces`); lifecycle (`create/init/cleanup/destroy/reload`); notifier `fw_tracer_event`.
- Dependencies/integration: depends on tracer-related firmware registers (`MTRC_CAP/CONF/CTRL/STDB`), EQ notifier registration, dedicated workqueue, kernel tracepoint `trace_mlx5_fw`, devlink fmsg export, and DMA-backed trace buffer mapped through an mkey.
- Risks/study notes: concurrency is nontrivial and split across work items plus `state_lock`; string-format parsing mutates `%llx` into `%x%x` and validates specifiers defensively, but malformed firmware strings still route to `BAD_FORMAT`; missed/overwritten blocks are detected heuristically via timestamps; ownership loss/reacquisition is first-class.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer.h`
- Purpose: data model and constants for firmware tracing.
- Key symbols: buffer sizing constants, `mlx5_fw_tracer`, `tracer_string_format`, saved-trace ring (`SAVED_TRACES_NUM`), tracer event structs/bitfield layouts, tracer states and enums.
- Dependencies/integration: shared by tracer implementation and tracepoint header; exposes lifecycle and dump/reload APIs.
- Risks/study notes: fixed maxima such as `TRACER_MAX_PARAMS` and `STRINGS_DB_SECTIONS_NUM` shape parser/storage behavior; bitfield structs encode hardware event layouts and are ABI-sensitive.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer_tracepoint.h`
- Purpose: tracepoint declaration for decoded firmware trace messages.
- Key symbols: `TRACE_EVENT(mlx5_fw)` with device name, timestamp, loss bit, event ID, and final rendered message.
- Dependencies/integration: depends on `fw_tracer.h` and kernel tracepoint support; emitted from `mlx5_tracer_print_trace`.
- Risks/study notes: this is the user-visible output of the tracer pipeline, so message formatting and field ordering effectively define the diagnostic interface.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.c`
- Purpose: devlink health reporter for vNIC-environment diagnostics, mainly counters and optional ICM consumption.
- Key symbols: `mlx5_reporter_vnic_diagnose_counters`, `mlx5_reporter_vnic_create/destroy`, helper `mlx5_reporter_vnic_diagnose_counter_icm`, reporter ops `mlx5_reporter_vnic_ops`.
- Dependencies/integration: uses `QUERY_VNIC_ENV`, `NIC_CAP`, `VHCA_ICM_CTRL` registers, devlink health reporter API, and per-capability gating before emitting fields.
- Risks/study notes: `mlx5_cmd_exec_inout` return value for `query_vnic_env` is ignored here, so output may reflect stale/zeroed stack data on command failure; ICM lookup for other vports depends on translating vport to VHCA ID.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.h`
- Purpose: exported interface for the vNIC health reporter.
- Key symbols: create/destroy prototypes and shared `mlx5_reporter_vnic_diagnose_counters`.
- Dependencies/integration: included by code wiring health reporters into device bring-up/teardown.
- Risks/study notes: header is minimal; all policy and error handling lives in the C file.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.c`
- Purpose: implements firmware resource-dump infrastructure: menu discovery, dump command construction, DMA-backed dump triggering, and dump iteration.
- Key symbols: `mlx5_rsc_dump_create/init/cleanup/destroy`; command helpers `mlx5_rsc_dump_cmd_create/destroy`; dump execution `mlx5_rsc_dump_next`; menu parsing `mlx5_rsc_dump_menu`.
- Dependencies/integration: depends on `RESOURCE_DUMP` register access, a protection domain + PA mkey, DMA-mapped pages, and firmware-provided menu records to map logical `mlx5_sgmt_type` to firmware segment types.
- Risks/study notes: unsupported segment types surface as `-EOPNOTSUPP`; menu parsing skips unrecognized names rather than failing; sequence-number mismatch after register access becomes `-EIO`; menu must be loaded successfully for later named dump requests to work.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.h`
- Purpose: public interface for resource dump support inside mlx5.
- Key symbols: `MLX5_RSC_DUMP_ALL`, opaque structs `mlx5_rsc_dump` / `mlx5_rsc_dump_cmd`, lifecycle and iteration APIs.
- Dependencies/integration: bridges core/en health code and other dump consumers to the resource-dump subsystem.
- Risks/study notes: callers must provide pages and manage iteration via `mlx5_rsc_dump_next`; header does not hide that the subsystem may be absent (`ERR`/`NULL` checks are required).

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/dpll.c`
- Purpose: auxiliary driver exposing SyncE-backed device timing state through the kernel DPLL subsystem.
- Key symbols: `struct mlx5_dpll`; hardware register helpers for `MSECQ` and `MSEES`; DPLL callbacks for lock status, mode, clock quality level, pin state, FFO; periodic notifier work; auxiliary driver probe/remove.
- Dependencies/integration: depends on Linux DPLL core, mlx5 auxiliary-device model, uplink-netdev blocking notifier, and SyncE-related firmware registers/capabilities. It registers one shared DPLL device and one pin keyed by firmware clock identity.
- Risks/study notes: state is polled every 500 ms rather than interrupt-driven; clock-quality mapping only accepts `network_option == 1` and a small set of SSM/enhanced-SSM combinations; probe forces SyncE admin status to free-running before registration and remove restores that state.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ecpf.c`
- Purpose: embedded-CPU PF support, especially enabling/disabling the external host PF HCA and cleaning up host-owned page accounting.
- Key symbols: `mlx5_read_embedded_cpu`, `mlx5_cmd_host_pf_enable_hca`, `mlx5_cmd_host_pf_disable_hca`, `mlx5_ec_init`, `mlx5_ec_cleanup`.
- Dependencies/integration: gated by `mlx5_core_is_ecpf()` and eswitch-manager policy; uses direct HCA commands and eswitch helpers to administratively manage host PF access.
- Risks/study notes: host PF enable/disable is skipped when ECPF-as-eswitch-manager is expected to administer host PF elsewhere; cleanup waits for host PF/VF page reclamation and only warns on timeout.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ecpf.h`
- Purpose: declarations and config gating for ECPF helpers.
- Key symbols: `MLX5_ECPU_BIT_NUM`, prototypes for read/init/cleanup and host PF HCA commands, plus stubbed inline no-op versions when `CONFIG_MLX5_ESWITCH` is disabled.
- Dependencies/integration: centralizes compile-time optionality.
- Risks/study notes: callers can invoke helpers unconditionally because non-eswitch builds compile to safe stubs.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en.h`
- Purpose: central header for the Ethernet datapath/control-plane implementation, defining constants, queue/channel/priv structs, state bits, feature flags, and a large API surface.
- Key symbols: MTU/WQE/stride/macros; core structs `mlx5e_params`, `mlx5e_cq`, `mlx5e_txqsq`, `mlx5e_xdpsq`, `mlx5e_icosq`, `mlx5e_rq`, `mlx5e_channel`, `mlx5e_channels`, `mlx5e_priv`, `mlx5e_profile`; many inline helpers such as `mlx5e_get_max_num_channels`, `mlx5e_get_max_sq_wqebbs`, `mlx5e_tx_mpwqe_supported`.
- Dependencies/integration: this is the shared contract for most `en/` code and touches netdev, XDP, page pools, devlink reporters, DCB, PTP, TLS/IPsec/PSP, flow steering, queue moderation, and hardware mlx5 objects.
- Risks/study notes: many enums must stay in sync with external string arrays/reporters; several limits are documented as “theoretical maximums” for static allocation correctness; the header mixes datapath layout and control interfaces, so ABI/offset stability matters for code using embedded structs or flexible arrays.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/channels.c`
- Purpose: small helper layer over `struct mlx5e_channels` for querying queue identifiers and toggling DIM on channel queues.
- Key symbols: `mlx5e_channels_get_num`, `mlx5e_channels_is_xsk`, `mlx5e_channels_get_regular_rqn`, `mlx5e_channels_get_xsk_rqn`, `mlx5e_channels_get_ptp_rqn`, and the RX/TX DIM change/toggle helpers.
- Dependencies/integration: depends on channel layout from `en.h` and DIM control APIs in `en/dim.h`; used by code that wants channel-agnostic access to RQNs or DIM state.
- Risks/study notes: DIM operations abort on first error and do not roll back previous channels; accessors use `WARN_ON_ONCE` for bad indices or missing XSK state rather than hard failure.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/channels.h`
- Purpose: public declarations for channel helper utilities.
- Key symbols: prototypes for channel count/state/RQN getters and DIM toggles.
- Dependencies/integration: lightweight interface for other Ethernet code.
- Risks/study notes: behavior details such as warnings and partial-progress failure are only visible in the C file.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/dcbnl.h`
- Purpose: DCB/CEE configuration definitions and optional API surface for mlx5e.
- Key symbols: `MLX5E_MAX_PRIORITY`, `mlx5e_cee_config`, `mlx5e_dcbx`, `mlx5e_dcbx_dp`, and initialization/app-management function declarations.
- Dependencies/integration: fully gated by `CONFIG_MLX5_CORE_EN_DCB`; non-DCB builds get empty inline stubs.
- Risks/study notes: this header stores pending/software-side DCB state, including fields explicitly noted as not readable from firmware (`tc_tsa`).

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/devlink.c`
- Purpose: creates nested devlink instances and devlink ports for mlx5e netdevices.
- Key symbols: `mlx5e_create_devlink`, `mlx5e_destroy_devlink`, `mlx5e_devlink_port_register`, `mlx5e_devlink_port_unregister`; static empty `mlx5e_devlink_ops`.
- Dependencies/integration: uses `devlink_alloc_ns`, nested-devlink linkage via `devl_nested_devlink_set`, and maps PF/uplink vs virtual functions to appropriate devlink port flavours and port indices.
- Risks/study notes: registration is unconditional once allocation succeeds; parent/switch ID is only set for PF eswitch managers using NIC system-image GUID.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/devlink.h`
- Purpose: declarations for mlx5e devlink creation and port registration.
- Key symbols: prototypes for nested devlink and port lifecycle.
- Dependencies/integration: included by mlx5e device setup/teardown paths.
- Risks/study notes: simple wrapper header; semantics come from the implementation.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/dim.h`
- Purpose: DIM-related declarations and small conversion helpers between mlx5 CQ period modes and generic DIM modes.
- Key symbols: `mlx5e_dim_cq_period_mode`, `mlx5e_cq_period_mode`, work function prototypes, `mlx5e_dim_rx_change`, `mlx5e_dim_tx_change`.
- Dependencies/integration: bridges Linux DIM APIs and mlx5 CQ period-mode enums.
- Risks/study notes: unexpected DIM mode values trigger `WARN_ON_ONCE` and fall back to EQE-based mode.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs.h`
- Purpose: main interface for mlx5e NIC flow steering and related tables.
- Key symbols: flow-table priority/level enums; structs `mlx5e_flow_table`, `mlx5e_l2_rule`, `mlx5e_promisc_table`, `mlx5e_l2_table`; APIs for TTC, VLAN/L2 mode programming, namespace getters/setters, ARFS/ethtool/PTP/UDP/ANY table accessors, trap helpers.
- Dependencies/integration: sits between netdevice logic and mlx5 flow-steering core; heavily conditioned by features like ARFS, TLS, IPsec/PSP, RXNFC.
- Risks/study notes: many features are optional stubs under config guards; several accessor/setter pairs imply opaque `mlx5e_flow_steering` internals live elsewhere, so this header is primarily a control-plane contract.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_ethtool.h`
- Purpose: optional ethtool steering interface declarations for flow steering.
- Key symbols: allocation/init/cleanup APIs and ethtool RX hash/NFC setters/getters.
- Dependencies/integration: active only with `CONFIG_MLX5_EN_RXNFC`; otherwise returns `-EOPNOTSUPP` or no-ops.
- Risks/study notes: callers can compile against a uniform interface regardless of RXNFC support because stubs preserve signatures.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.c`
- Purpose: creates dedicated traffic-type redirect flow tables for UDP dport matching and generic ethertype matching, and rewires TTC defaults into them.
- Key symbols: internal table owners `mlx5e_fs_udp` and `mlx5e_fs_any`; creation/destruction APIs `mlx5e_fs_tt_redirect_udp_create/destroy`, `mlx5e_fs_tt_redirect_any_create/destroy`; rule adders `mlx5e_fs_tt_redirect_udp_add_rule`, `mlx5e_fs_tt_redirect_any_add_rule`.
- Dependencies/integration: uses mlx5 flow tables/groups/rules, TTC default-destination forwarding, and `mlx5e_fs_*` accessors from `en/fs.h`; refcounted so multiple users can share the redirect tables.
- Risks/study notes: table sizes reserve a huge match group (`BIT(16)`) plus a default group; enable/disable works by mutating TTC destinations, so failures leave partial steering rewrites possible; unsupported traffic types map to `-EINVAL`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.h`
- Purpose: exported interface for the traffic-type redirect helper tables.
- Key symbols: destroy helper `mlx5e_fs_tt_redirect_del_rule`, UDP and ANY create/destroy/add-rule prototypes.
- Dependencies/integration: consumed by feature code that wants to steer subsets of TTC traffic to dedicated TIRs.
- Risks/study notes: header is intentionally narrow; lifetime management relies on the refcounting implemented in the C file.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/health.c`
- Purpose: mlx5e health utility layer for reporters, CQ/EQ diagnostics, SQ recovery, channel reopen recovery, and resource-dump export through devlink fmsg.
- Key symbols: reporter lifecycle `mlx5e_health_create_reporters/destroy_reporters`; diag emitters `mlx5e_health_cq_diag_fmsg`, `mlx5e_health_eq_diag_fmsg`; recovery helpers `mlx5e_health_sq_to_ready`, `mlx5e_health_recover_channels`, `mlx5e_health_channel_eq_recover`; dump helpers `mlx5e_health_rsc_fmsg_dump`, `mlx5e_health_queue_dump`.
- Dependencies/integration: ties Ethernet queue structures to core resource-dump support and devlink health reporters; takes locks (`rtnl`, `netdev_lock`, `state_lock`) before channel recovery.
- Risks/study notes: `mlx5_core_query_cq` return value is ignored in `mlx5e_health_cq_diag_fmsg`; binary dump emission chunks large resources into 1 KiB pieces for devlink; health reporting either uses devlink reporters or directly invokes recovery callbacks when reporters are absent.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/health.h`
- Purpose: declarations for mlx5e health/reporter helpers and a small CQE-syndrome predicate.
- Key symbols: `cqe_syndrome_needs_recover`, reporter function prototypes, `MLX5E_REPORTER_PER_Q_MAX_LEN`, `struct mlx5e_err_ctx`, dump/recovery APIs.
- Dependencies/integration: shared by reporter and queue-management code; pulls in `diag/rsc_dump.h` for queue/resource dumping.
- Risks/study notes: `mlx5e_err_ctx` formalizes a recover/dump callback pair, showing the reporter layer expects per-error-type custom recovery and dump logic.
