## `sources/bpf-next/drivers/infiniband/ulp/srp/ib_srp.c`
Purpose: SRP initiator driver over InfiniBand/RDMA. It binds as an `ib_client`, exposes per-port sysfs class devices for target creation, creates SCSI hosts, connects initiator channels, maps SCSI I/O into SRP IUs, and handles reconnect / teardown / transport errors.

Important symbols and configuration:
- Module params tune request sizing and transport behavior: `cmd_sg_entries`, `indirect_sg_entries`, `allow_ext_sg`, `register_always`, `never_register`, `use_imm_data`, `max_imm_data`, `ch_count`, reconnect timers via `srp_tmo_ops`.
- Core object graph: `srp_device` (HCA-wide PD/MR capabilities), `srp_host` (local IB port), `srp_target_port` (remote target), `srp_rdma_ch` (per-channel QP/CQ/CM state), `srp_request` (per-SCSI command private state).
- Connection setup path: `srp_add_one()` -> `srp_add_port()` -> sysfs `add_target_store()` -> `srp_parse_options()` -> `srp_new_cm_id()` / `srp_create_ch_ib()` / `srp_connect_ch()` -> `srp_add_target()`.
- Data path: `srp_queuecommand()` builds `SRP_CMD`, `srp_map_data()` chooses immediate/direct/indirect descriptors, `srp_post_send()` transmits, `srp_recv_done()` dispatches `SRP_RSP` / credit / AER handling.
- Memory registration path: FR pool helpers `srp_create_fr_pool()`, `srp_fr_pool_get/put()`, `srp_map_finish_fr()`; fallback direct/global-RKey logic when possible.

Dependencies:
- Linux SCSI midlayer and SRP transport (`scsi_transport_srp.h`, `srp_attach_transport()`).
- RDMA stack: IB verbs, IB CM, RDMA CM, SA path queries, DMA mapping APIs.
- Kernel workqueues/completions/spinlocks for async connection and error handling.

Integration role:
- This is the initiator-side bridge between block/SCSI requests and SRP wire protocol.
- It also exposes operational control via sysfs: `add_target`, host attributes (`id_ext`, `ioc_guid`, `req_lim`, `ch_count`, etc.).
- Reconnect/error integration is wired into `srp_function_template` (`reconnect`, `rport_delete`, `terminate_rport_io`).

Risks:
- Concurrency is dense: `req_lim`, `free_tx`, `req->scmnd`, reconnect, removal, and CQ callbacks must stay consistent.
- FR pool exhaustion and `ib_post_send()` failures can degrade to `QUEUE_FULL`/I/O failure; `mr_per_cmd` sizing is critical.
- Dual IB/CM vs RDMA/CM logic duplicates state transitions and redirect/reject handling.
- Target teardown races are explicitly guarded (`target->state`, `ch->target = NULL`, remove workqueue), which signals prior bug pressure here.
- Descriptor/mapping correctness is subtle: immediate-data sizing, indirect table registration, global-RKey use, and DMA sync ordering are all protocol- and HCA-sensitive.

Study notes:
- Read this with `ib_srp.h` and `<scsi/srp.h>`; many invariants are encoded in the struct layout and SRP opcode formats.
- Follow three main flows first: `add_target_store()`, `srp_queuecommand()`, and `srp_rport_reconnect()`.
- The `BUILD_BUG_ON()` checks in module init show the ABI-sensitive wire structs this file assumes.

## `sources/bpf-next/drivers/infiniband/ulp/srp/ib_srp.h`
Purpose: shared type/constant header for the SRP initiator. It defines queue sizing, protocol-related limits, channel/target state enums, and the in-memory layout of all hot-path objects.

Important symbols and configuration:
- Queue and IU constants: `SRP_DEFAULT_QUEUE_SIZE`, `SRP_DEFAULT_CMD_SQ_SIZE`, `SRP_MAX_PAGES_PER_MR`, `SRP_MAX_ADD_CDB_LEN`, `SRP_IMM_DATA_OFFSET`.
- Target/channel lifecycle enums: `srp_target_state`, `srp_iu_type`.
- Core structs:
  - `srp_device`: PD, page size/mask, FR capability.
  - `srp_host`: per-local-port target list and add-target serialization.
  - `srp_target_port`: remote target identity, SCSI host, channel array, transport mode, runtime tuning.
  - `srp_rdma_ch`: hot-path request credits plus CM/QP/CQ state.
  - `srp_request`: per-command mapping state including FR descriptors and indirect table DMA address.
  - `srp_fr_pool`, `srp_map_state`: FR and mapping helpers.

Dependencies:
- SCSI types, RDMA verbs/CM/SA, scatterlists, Linux list/mutex primitives.

Integration role:
- Establishes the memory and state model used by `ib_srp.c`.
- Encodes cacheline intent: `srp_rdma_ch` and `srp_target_port` place hot-path fields first and annotate cacheline alignment.

Risks:
- Many fields are accessed from IRQ/completion and process context; comments identify hot-path grouping but not all locking rules.
- Wire-format-related constants (`SRP_IMM_DATA_OFFSET`, queue-size reservations) are easy to break if struct sizes or protocol assumptions change.

Study notes:
- Use this file as the index for ownership: which fields are per-device, per-port, per-target, per-channel, per-command.
- The comments are high-signal and explain why several layout choices matter for performance and correctness.

## `sources/bpf-next/drivers/infiniband/ulp/srpt/Kconfig`
Purpose: build-time switch for SRP target support.

Important symbols and configuration:
- `CONFIG_INFINIBAND_SRPT` is a `tristate`.
- Depends on `INFINIBAND`, `INFINIBAND_ADDR_TRANS`, and `TARGET_CORE`.

Dependencies:
- Requires the RDMA stack plus the Linux target core/LIO subsystem.

Integration role:
- Gates compilation of the SRP target driver module/object.
- The help text positions SRPT as target-side SRP over RDMA.

Risks:
- No extra selects here; integrators must satisfy target-core and InfiniBand address translation dependencies explicitly.

Study notes:
- This file is the top-level enable bit for `ib_srpt.o`; runtime behavior is mostly configured later through configfs and module params.

## `sources/bpf-next/drivers/infiniband/ulp/srpt/Makefile`
Purpose: Kbuild glue for the SRP target.

Important symbols and configuration:
- `obj-$(CONFIG_INFINIBAND_SRPT) += ib_srpt.o`

Dependencies:
- Purely driven by `CONFIG_INFINIBAND_SRPT`.

Integration role:
- Produces a single module/object from `ib_srpt.c` and its included headers.

Risks:
- None in isolation; all complexity is in source and Kconfig.

Study notes:
- Minimal but confirms there is no multi-object split for SRPT in this subset.

## `sources/bpf-next/drivers/infiniband/ulp/srpt/ib_dm_mad.h`
Purpose: device-management MAD wire definitions used by SRPT for InfiniBand discovery / management replies.

Important symbols and configuration:
- DM status codes: `DM_MAD_STATUS_UNSUP_METHOD`, `..._UNSUP_METHOD_ATTR`, `..._INVALID_FIELD`, `..._NO_IOC`.
- DM attribute IDs: `DM_ATTR_CLASS_PORT_INFO`, `DM_ATTR_IOU_INFO`, `DM_ATTR_IOC_PROFILE`, `DM_ATTR_SVC_ENTRIES`.
- ABI structs:
  - `ib_dm_mad`: exact 64-byte management header plus payload.
  - `ib_dm_iou_info`, `ib_dm_ioc_profile`, `ib_dm_svc_entries`.

Dependencies:
- `rdma/ib_mad.h` and Linux integer types.

Integration role:
- Provides the wire-format contracts consumed in `ib_srpt.c` MAD handlers.
- The comments explicitly tie layouts to InfiniBand Architecture spec sections and `IB_MGMT_DEVICE_HDR` / `IB_MGMT_DEVICE_DATA` sizing.

Risks:
- Strong ABI sensitivity: size/layout mismatches would corrupt on-wire MADs.
- The code comments note that SRPT does not use RMPP despite embedding the header; that assumption matters for maximum payload size.

Study notes:
- Treat this as protocol schema, not business logic.
- Cross-check field meanings with the corresponding `srpt_get_*()` helpers in `ib_srpt.c`.

## `sources/bpf-next/drivers/infiniband/ulp/srpt/ib_srpt.c`
Purpose: SRP target driver. It accepts SRP login over IB CM or RDMA CM, exposes target ports through target-core configfs, serves InfiniBand device-management MADs, parses incoming SRP IUs, performs RDMA read/write data movement, and queues SCSI target-core responses back to initiators.

Important symbols and configuration:
- Module params: `srp_max_req_size`, `srpt_srq_size`, `srpt_service_guid`.
- Global orchestration:
  - `srpt_client`: `ib_client` registration.
  - `srpt_dev_list` + `srpt_dev_lock`: live HCA inventory for configfs lookups.
  - `rdma_cm_port` / `rdma_cm_id`: optional RDMA/CM listener controlled through configfs.
  - per-size kmem-cache registry via `srpt_memory_caches`.
- Major functional areas:
  - MAD/discovery support: `srpt_refresh_port()`, `srpt_mad_recv_handler()`, `srpt_get_class_port_info()`, `srpt_get_iou()`, `srpt_get_ioc()`, `srpt_get_svc_entries()`.
  - Connection/session setup: `srpt_cm_req_recv()` validates `SRP_LOGIN_REQ`, allocates `srpt_rdma_ch`, QP/CQ/IO context rings, creates target-core session, sends login response/reject.
  - QP/channel lifecycle: `srpt_create_ch_ib()`, `srpt_init_ch_qp()`, `srpt_ch_qp_rtr()`, `srpt_ch_qp_rts()`, `srpt_disconnect_ch()`, `srpt_close_ch()`, `srpt_release_channel_work()`.
  - Request parsing/data movement: `srpt_get_desc_tbl()` parses direct/indirect/immediate descriptors; `srpt_alloc_rw_ctxs()` builds `rdma_rw_ctx` chains; `srpt_write_pending()` drives initiator-to-target RDMA reads.
  - Command processing: `srpt_handle_cmd()`, `srpt_handle_tsk_mgmt()`, `srpt_queue_response()`, `srpt_build_cmd_rsp()`, `srpt_build_tskmgmt_rsp()`.
  - Configfs fabric ops: `srpt_make_tport()`, `srpt_make_tpg()`, `srpt_enable_tpg()`, TPG attributes for RDMA size, response size, SQ size, SRQ usage, and discovery attribute `rdma_cm_port`.

Dependencies:
- Target core (`target_core_base.h`, `target_core_fabric.h`) for sessions, ACLs, TMRs, command execution.
- RDMA stack: verbs, CM, MAD, `rdma_rw_ctx`.
- SRP wire definitions from `<scsi/srp.h>` plus local `ib_dm_mad.h` / `ib_srpt.h`.

Integration role:
- This is the target-side peer of `ib_srp.c`.
- It bridges configfs-managed LIO target portals to SRP network endpoints and initiator sessions.
- It supports both InfiniBand CM service-ID login and IP/RDMA-CM login.

Risks:
- State machines are complex and partially distributed: channel states (`CH_*`), command states (`SRPT_STATE_*`), target-core lifetimes, and CM ownership must stay aligned.
- `srpt_cm_req_recv()` has many ownership-transfer branches for `cm_id`, session, rings, caches, and rejection cleanup; easy place for leaks/use-after-free.
- Backpressure behavior relies on `req_lim`, `sq_wr_avail`, and `cmd_wait_list`; incorrect accounting can deadlock or overrun queues.
- Immediate-data support depends on 512-byte buffer alignment and exact offset math.
- Toggling `use_srq` disables/enables ports and reconfigures shared receive resources under multiple mutexes; that path is operationally sensitive.
- MAD support intentionally tolerates failures when SR-IOV blocks device-management capabilities; discovery functionality may degrade without failing the whole driver.

Study notes:
- Read in this order: `srpt_cm_req_recv()`, `srpt_handle_new_iu()`, `srpt_queue_response()`, then configfs setup near `srpt_template`.
- `srpt_release_channel_work()` is the key teardown path.
- The file mixes transport, protocol, and target-core responsibilities; `ib_srpt.h` is essential to keep structure ownership straight.

## `sources/bpf-next/drivers/infiniband/ulp/srpt/ib_srpt.h`
Purpose: shared constants, state enums, and structures for the SRP target driver.

Important symbols and configuration:
- SRP target protocol constants missing from generic `scsi/srp.h`: `SRP_PROTOCOL`, `SRP_IO_SUBCLASS`, capability bits, task-management status codes, task attribute values.
- Queue/message sizing constants: `DEF_SRPT_SQ_SIZE`, `MAX_SRPT_RQ_SIZE`, `DEFAULT_MAX_REQ_SIZE`, `DEFAULT_MAX_RSP_SIZE`, `DEFAULT_MAX_RDMA_SIZE`.
- State enums:
  - `srpt_command_state` for command lifecycle.
  - `rdma_ch_state` for connection lifecycle.
- Core structs:
  - `srpt_send_ioctx`, `srpt_recv_ioctx`, `srpt_rw_ctx`.
  - `srpt_rdma_ch` for per-session channel state.
  - `srpt_nexus` for I_T nexus identity.
  - `srpt_port`, `srpt_port_id`, `srpt_tpg`, `srpt_device`.

Dependencies:
- RDMA verbs/CM/RW helpers, SRP wire definitions, target-core types.

Integration role:
- Encodes the SRPT driver’s object model and sizing policy used throughout `ib_srpt.c`.
- Links transport-layer objects to target-core objects (`se_cmd`, `se_session`, `se_portal_group`, `se_wwn`).

Risks:
- Several comments document required sequencing and ownership; violating them would break teardown or command completion.
- Many limits are ABI/protocol derived (`MIN_MAX_REQ_SIZE`, `SRP_MAX_IMM_DATA_OFFSET`, `MIN_MAX_RSP_SIZE`) and should not be adjusted casually.

Study notes:
- This is the map for understanding `ib_srpt.c`.
- Pay attention to which fields are atomic, RCU-protected, mutex-protected, or only safe in CQ context.

## `sources/bpf-next/drivers/input/Kconfig`
Purpose: top-level Kconfig menu for the Linux input subsystem.

Important symbols and configuration:
- `CONFIG_INPUT` is the master switch; defaults to `y`.
- User-facing interface options include `INPUT_MOUSEDEV`, `INPUT_JOYDEV`, `INPUT_EVDEV`, `INPUT_APMPOWER`.
- Library/helper options: `INPUT_FF_MEMLESS`, `INPUT_SPARSEKMAP`, `INPUT_MATRIXKMAP`, hidden `INPUT_VIVALDIFMAP`.
- Pulls in subordinate Kconfig trees for keyboard, mouse, joystick, tablet, touchscreen, misc, `rmi4`, `serio`, `gameport`.

Dependencies:
- Standard Kconfig dependencies such as `LEDS_CLASS`, `APM_EMULATION`, `KUNIT`.

Integration role:
- Organizes the input subsystem build matrix and feature exposure.
- `INPUT_APMPOWER` here is what enables the `apm-power.c` bridge module.

Risks:
- Hidden/defaulted options mean some features are transitively enabled by other drivers rather than selected directly.
- `INPUT` disabled removes the entire input stack and all submenu logic under `if INPUT`.

Study notes:
- For this subset, the main tie-in is that `INPUT_APMPOWER` depends on both input and APM emulation.
- The file is declarative; behavior lives in `Makefile` and individual drivers.

## `sources/bpf-next/drivers/input/Makefile`
Purpose: Kbuild manifest for the input subsystem.

Important symbols and configuration:
- Builds `input-core.o` from `input.o`, `input-compat.o`, `input-mt.o`, `input-poller.o`, `ff-core.o`, `touchscreen.o`, `touch-overlay.o`.
- Maps config flags to standalone objects (`ff-memless.o`, `input-leds.o`, `mousedev.o`, `joydev.o`, `evdev.o`, `apm-power.o`) and subdirectories.

Dependencies:
- Directly keyed off `CONFIG_INPUT*`, `CONFIG_RMI4_CORE`.

Integration role:
- Controls which input core pieces and drivers are linked into the kernel/module set.
- `obj-$(CONFIG_INPUT_APMPOWER) += apm-power.o` is the only build hook for the APM bridge in this subset.

Risks:
- None locally; but ordering/grouping can matter for link composition and module boundaries.

Study notes:
- This file is the source-to-config map for the input subtree.
- Useful for checking whether a symbol produces a module or contributes to a composite object.

## `sources/bpf-next/drivers/input/apm-power.c`
Purpose: tiny input handler that converts input power-key events into APM suspend requests.

Important symbols and configuration:
- `system_power_event()` only handles `KEY_SUSPEND`, calling `apm_queue_event(APM_USER_SUSPEND)`.
- `apmpower_event()` filters for key-down (`value == 1`) and `EV_PWR`.
- Standard input handler plumbing:
  - `apmpower_connect()` allocates/registers/opens an `input_handle`.
  - `apmpower_disconnect()` closes/unregisters/frees it.
  - `apmpower_ids` matches devices with `EV_PWR`.

Dependencies:
- Linux input core, APM emulation, PM headers.
- Runtime registration via `input_register_handler()` in `apmpower_init()`.

Integration role:
- Passive bridge module: it subscribes to input devices that emit power events and requests suspend through the legacy APM emulation layer.

Risks:
- Extremely narrow functionality: only `KEY_SUSPEND` is acted on; other power events are ignored.
- Depends on legacy APM emulation being present; otherwise the config option cannot be enabled.

Study notes:
- Good example of a minimal `input_handler`.
- The driver has no state beyond per-device `input_handle`, so lifecycle is straightforward.
