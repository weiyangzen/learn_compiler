## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_hsi.h`

This chunk is a hardware/software interface header defining firmware-facing connection contexts and ramrod payloads for QLogic/Broadcom `qed` networking offloads. The visible portion is almost entirely ABI layout: packed-looking C structs using fixed-width `u8`, `__le16`, `__le32`, `struct regpair`, and many bit-mask/shift macros for fields inside firmware context flag bytes.

Important symbol groups:

- RoCE context definitions: `mstorm_roce_*`, `tstorm_roce_*`, `ustorm_roce_*`, `xstorm_roce_*`, `ystorm_roce_*` aggregate contexts split by firmware “storm” engines and requester/responder roles. Fields track queue-manager presence, flush/error condition flags, completion-function state bits, PSNs, SQ/RQ producer/consumer indices, DPI, physical queue IDs, retransmit/error counters, and eDPM/DPM flags.
- `enum roce_flavor`: identifies `PLAIN_ROCE`, `RROCE_IPV4`, and `RROCE_IPV6`.
- iWARP ABI: `*_iwarp_conn_st_ctx`, `*_iwarp_conn_ag_ctx`, `struct iwarp_conn_context`, and ramrod payloads such as `iwarp_create_qp_ramrod_data`, `iwarp_modify_qp_ramrod_data`, `iwarp_mpa_offload_ramrod_data`, `iwarp_tcp_offload_ramrod_data`.
- iWARP event/config enums: `iwarp_eqe_async_opcode`, `iwarp_eqe_sync_opcode`, `iwarp_fw_return_code`, `iwarp_ramrod_cmd_id`, `mpa_negotiation_mode`, `mpa_rtr_type`, and `iwarp_modify_qp_new_state_type`.
- FCoE ABI: storm contexts and aggregate `fcoe_conn_context`, plus offload/init/stat/terminate ramrod wrapper structs and enums `fcoe_event_type`, `fcoe_ramrod_cmd_id`.
- iSCSI ABI: combined TCP/iSCSI storm context placeholders, aggregate `iscsi_conn_context`, and `iscsi_init_ramrod_params`.

Dependencies visible in the chunk include shared firmware layout types and protocol-specific payloads defined elsewhere in the same header or included headers: `regpair`, `timers_context`, `ustorm_rdma_conn_ag_ctx`, `rdma_srq_id`, `rdma_init_func_ramrod_data`, `tcp_init_params`, `tcp_offload_params_opt2`, `fcoe_wqe`, `fcoe_conn_offload_ramrod_data`, `fcoe_conn_terminate_ramrod_data`, `fcoe_init_func_ramrod_data`, `fcoe_stat_ramrod_data`, `iscsi_spe_func_init`, `pb_context`.

Integration role: this file is not implementing algorithms; it freezes binary layouts and bit assignments shared between the Linux driver and NIC firmware. Driver code will populate these structs for ramrod commands, inspect completion/event data, and map connection state into per-storm context memory. The many `*_MASK`/`*_SHIFT` macros are the contract for setting individual bits in `flagsN` bytes without C bitfields.

Risks:

- ABI fragility is high. Reordering fields, changing integer widths, adding padding, or using host-endian values where `__le16`/`__le32` is expected would break firmware communication.
- The flag namespace is dense and repetitive; copy/paste mistakes are plausible. Example-visible naming inconsistency: `XSTORM_ROCE_REQ_CONN_AG_CTX_FMR_ENDED_CF_MASK` pairs with `XSTORM_ROCE_REQ_CONN_AG_CTX_FME_ENDED_CF_EN_MASK`, which may be intentional firmware naming or a typo, but is worth verifying before use.
- Many placeholders are named `reserved`, `regN`, `byteN`, or `wordN`; callers need external firmware documentation or neighboring code to know valid semantics.
- Several contexts contain protocol-specific queue indices and producer/consumer counters. Incorrect updates could cause queue stalls, bad completions, or firmware cleanup failures.
- These definitions depend on compiler layout matching firmware expectations. Any build option or annotation change affecting alignment would be dangerous.

Study notes:

- Treat this as generated or firmware-owned ABI, not normal driver model code.
- Prefer existing helper macros/functions in the driver for setting flag fields; direct open-coded shifts should match the `*_MASK`/`*_SHIFT` constants exactly.
- Read aggregate contexts such as `iwarp_conn_context`, `fcoe_conn_context`, and `iscsi_conn_context` as memory maps assembled from per-storm sections.
- The visible protocols share a pattern: static storm context structs, aggregate/action context structs with condition-function/rule-enable flags, ramrod data structs for commands, and enums for command IDs/events/statuses.
