# Research: sources/bpf-next/drivers/scsi/ibmvscsi/ibmvfc.h

Source group: `group-003208-980029a5448a`
Grouped report: `Docs/researches/groups/group-003208-980029a5448a_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi/ibmvfc.h`
Purpose: shared driver/protocol header defining the IBM VFC wire-format ABI, driver constants, queue/event/target/host data structures, enums, flags, and tracing/logging helpers used by `ibmvfc.c`.

- Important symbols/configuration:
  - Driver defaults and tuning constants: timeouts, queue depths, max targets/LUNs, multiqueue/channel defaults, retry limits, trace sizing, and dev-loss timeout.
  - Protocol opcodes and status spaces: `enum ibmvfc_mad_types`, `enum ibmvfc_crq_valid`, `enum ibmvfc_cmd_status_flags`, FC/VIOS error enums, async-event enums.
  - Packed on-wire MAD and IU structs such as `ibmvfc_mad_common`, `ibmvfc_npiv_login*`, `ibmvfc_discover_targets`, `ibmvfc_port_login`, `ibmvfc_process_login`, `ibmvfc_query_tgt`, `ibmvfc_tmf`, `ibmvfc_cmd`, `ibmvfc_passthru_mad`, `ibmvfc_channel_*`.
  - Runtime state objects: `ibmvfc_target`, `ibmvfc_event`, `ibmvfc_event_pool`, `ibmvfc_queue`, `ibmvfc_channels`, `ibmvfc_host`.
  - State enums encode the core control-flow model: `ibmvfc_target_action`, `ibmvfc_host_action`, `ibmvfc_host_state`, `ibmvfc_msg_fmt`, `ibmvfc_protocol`.
  - Logging/trace macros (`tgt_dbg`, `ibmvfc_log`, `ENTER`, `LEAVE`) and conditional trace-file helpers hinge on `CONFIG_SCSI_IBMVFC_TRACE`.

- Dependencies:
  - Pulls kernel list/type infrastructure and `scsi/viosrp.h`; many structs embed `srp_direct_buf`, `scsi_lun`, `fc_rport_identifiers`, completions, timers, and IRQ handler types through included kernel headers.

- Integration role:
  - Serves as both device-driver internal schema and VIOS/hypervisor message contract. The heavy use of `__packed` and `__aligned` shows these layouts are ABI-relevant, not just in-memory convenience structs.
  - The union `ibmvfc_iu` is the central transport payload type used for both command and management traffic.

- Risks:
  - ABI sensitivity is high: field order, packing, alignment, and endianness conversions must match firmware exactly.
  - Some sizing macros are subtle, especially `IBMVFC_NUM_INTERNAL_REQ`, which depends on the runtime global `disc_threads`; that couples header sizing policy to a mutable module parameter.
  - Fixed-size buffers and arrays (`IBMVFC_MAX_NAME`, `IBMVFC_MAX_CHANNELS`, trace ring) make bounds and negotiated limits important.
  - The same fields are reused with multiple semantic meanings in places, e.g. status/error vs FC reason/explain comments, so callers must know context.

- Study notes:
  - Read `ibmvfc_mad_common` first, then the login/discovery/login-to-target MAD structs, then `ibmvfc_cmd` and `ibmvfc_passthru_mad`.
  - The runtime model becomes clear by mapping `ibmvfc_host` + `ibmvfc_queue` + `ibmvfc_event` to the state enums and action callbacks used in `ibmvfc.c`.
  - The distinction between v1/v2 `ibmvfc_cmd` layout is important; capability bit `IBMVFC_HANDLE_VF_WWPN` selects which IU/rsp offsets the C file uses.
