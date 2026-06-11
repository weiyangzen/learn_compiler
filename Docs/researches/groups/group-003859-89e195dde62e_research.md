## `sources/bpf-next/include/trace/events/rxrpc.h`
- Purpose: defines the AF_RXRPC tracepoint schema and most of the symbolic vocab for RxRPC state, packet flow, congestion control, PMTU discovery, timers, retransmit, security handshakes, and object lifetime/refcount debugging.
- Important symbols/configuration: large `EM`/`E_` macro tables build compact `__mode(byte)` enums plus `TRACE_DEFINE_ENUM()` exports and `__print_symbolic()` mappings; many `TRACE_EVENT`s snapshot live protocol structs such as `rxrpc_call`, `rxrpc_connection`, `rxrpc_peer`, `rxrpc_skb_priv`, `rxrpc_txqueue`, and wire headers.
- Dependencies/integration/risk/study notes: depends on Linux tracepoint infrastructure plus many RxRPC-internal types and fields; inclusion pattern is standard with `TRACE_HEADER_MULTI_READ` and trailing `<trace/define_trace.h>`. Visible risks: `enum rxrpc_propose_ack_outcome { rxrpc_propose_ack_outcomes }` references a macro not shown here, so this file relies on an external definition or would fail; many tracepoints dereference deep internal state, so field renames/layout changes in RxRPC are tightly coupled to this header.

## `sources/bpf-next/include/trace/events/sched.h`
- Purpose: central scheduler tracepoint header covering kthread lifecycle, wakeups, context switches, migrations, process fork/exec/exit/wait, schedstats, NUMA balancing, and internal non-tracefs hooks.
- Important symbols/configuration: `sched_wakeup_template`, `sched_process_template`, and schedstat event classes reduce duplication; `__trace_sched_switch_state()` normalizes task state for `sched_switch`; `CONFIG_SCHEDSTATS`, `CONFIG_DETECT_HUNG_TASK`, and `CONFIG_NUMA_BALANCING` gate major chunks of instrumentation.
- Dependencies/integration/risk/study notes: depends on `task_struct`, NUMA helpers, `linux_binprm`, and scheduler internals; integrates both user-visible `TRACE_EVENT`s and internal `DECLARE_TRACE*` hooks for testing/debugging only. Study the distinction between `sched_waking` and `sched_wakeup`, and note that several comments explicitly call out incomplete SCHED_DEADLINE coverage.

## `sources/bpf-next/include/trace/events/sched_ext.h`
- Purpose: lightweight tracing for `sched_ext` events, mainly free-form dump lines, named delta events, and load-balancer bypass summaries.
- Important symbols/configuration: `sched_ext_dump`, `sched_ext_event`, and `sched_ext_bypass_lb` are simple string/scalar tracepoints; no event classes or config guards appear in this file.
- Dependencies/integration/risk/study notes: depends only on tracepoint core types; intended as a narrow observability surface for external scheduler extensions. Because payloads are minimal and partly string-based, higher-level semantics must be reconstructed from emitting code elsewhere.

## `sources/bpf-next/include/trace/events/scmi.h`
- Purpose: traces SCMI fast-channel calls, transfer lifecycle, RX completion, and raw message payload dumps.
- Important symbols/configuration: `TRACE_SCMI_MAX_TAG_LEN` bounds the copied tag; events like `scmi_xfer_begin`, `scmi_xfer_response_wait`, `scmi_xfer_end`, and `scmi_msg_dump` encode transfer IDs, protocol/message IDs, sequence numbers, polling mode, inflight depth, status, and payload bytes via dynamic arrays.
- Dependencies/integration/risk/study notes: depends on SCMI message metadata conventions and trace helpers like `__print_hex_str`; integrates at transport/protocol boundary rather than per-device logic. Raw payload dumping is useful for ABI debugging but increases sensitivity to buffer length correctness and message confidentiality.

## `sources/bpf-next/include/trace/events/scsi.h`
- Purpose: traces SCSI command dispatch, dispatch failures, completion/timeout, and error-handler wakeups with strong command/result decoding.
- Important symbols/configuration: large `show_opcode_name`, `show_hostbyte_name`, `show_statusbyte_name`, `show_prot_op_name`, and `show_rtn_name` symbolic tables; `scsi_dispatch_cmd_start/error` and `scsi_cmd_done_timeout_template` capture host/channel/id/lun, tags, SG counts, protection mode, raw CDB bytes, and normalized sense data.
- Dependencies/integration/risk/study notes: depends on `struct scsi_cmnd`, request tags, sense parsing, and a helper `scsi_trace_parse_cdb()` declared but implemented elsewhere. This header is tightly coupled to SCSI midlayer layouts, and the printed result hardcodes `"DRIVER_OK"` / `"COMMAND_COMPLETE"` in the completion template, so interpretation is focused on host/status/sense rather than every result subfield.

## `sources/bpf-next/include/trace/events/sctp.h`
- Purpose: exposes SCTP association/path congestion and path-MTU state for probing transport behavior.
- Important symbols/configuration: `sctp_probe_path` logs per-transport address/state/cwnd/ssthresh/flight/pathmtu; `sctp_probe` logs association-level mark, ports, path MTU, rwnd, and unacked data.
- Dependencies/integration/risk/study notes: depends on SCTP endpoint/association/transport/chunk internals and uses raw pointer-cast association IDs as stable-enough correlation tokens. The events are compact and transport-focused, so chunk content or detailed state machine transitions are not visible here.

## `sources/bpf-next/include/trace/events/signal.h`
- Purpose: traces signal generation and actual delivery, including synthesized siginfo handling for special kernel send paths.
- Important symbols/configuration: `TP_STORE_SIGINFO` normalizes `SEND_SIG_NOINFO` and `SEND_SIG_PRIV`; local enum values such as `TRACE_SIGNAL_DELIVERED` and `TRACE_SIGNAL_IGNORED` document generation outcomes; `signal_generate` and `signal_deliver` record signal number, `si_errno`, `si_code`, target/delivery metadata, and handler flags.
- Dependencies/integration/risk/study notes: depends on kernel signal/task structures and assumes callers may pass sentinel non-pointer values instead of real siginfo. Study note: generation and delivery are intentionally not one-to-one, which the comments call out explicitly.

## `sources/bpf-next/include/trace/events/siox.h`
- Purpose: traces SIOX bus payloads moved into and out of per-device windows in the master buffer.
- Important symbols/configuration: `siox_set_data` dumps inbound bytes copied from `smaster->buf + bufoffset` using `sdevice->inbytes`; `siox_get_data` does the analogous outbound/status dump using `outbytes` and `status_clean`.
- Dependencies/integration/risk/study notes: depends on `siox_master`/`siox_device` definitions not shown here and uses dynamic arrays sized directly from device byte counts. Risk is mostly around buffer offset/length correctness because the trace copies raw device payloads verbatim.

## `sources/bpf-next/include/trace/events/skb.h`
- Purpose: traces `sk_buff` freeing/consumption and datagram copy operations, with drop-reason decoding for frees.
- Important symbols/configuration: `DEFINE_DROP_REASON(FN, FN)` exports every `SKB_DROP_REASON_*` enum; `kfree_skb` records address, caller symbol, protocol, optional receiving socket, and symbolic drop reason; `consume_skb` and `skb_copy_datagram_iovec` are minimal helpers.
- Dependencies/integration/risk/study notes: depends on `skbuff.h`, `netdevice.h`, and the drop-reason macro set defined elsewhere. Integration role is generic network-buffer observability across the stack; free-site attribution via `%pS` is especially useful for postmortem drop analysis.

## `sources/bpf-next/include/trace/events/smbus.h`
- Purpose: instruments SMBus transfer requests, replies, and final status in the I2C core SMBus path.
- Important symbols/configuration: three `TRACE_EVENT_CONDITION` events split write requests, read requests, and read/proc-call replies based on `read_write`, protocol, and result; payload capture logic switches on `I2C_SMBUS_*` protocol to decide how many bytes to copy from `union i2c_smbus_data`.
- Dependencies/integration/risk/study notes: depends on `linux/i2c.h` constants and the SMBus core calling conventions; integrates close to `i2c_smbus_xfer()`. The protocol-specific length logic is the main ABI detail to study, especially block-length handling via `data->block[0] + 1`.

## `sources/bpf-next/include/trace/events/sock.h`
- Purpose: traces generic socket pressure/state events for receive queue exhaustion, buffer-accounting limits, inet state transitions, async errors, readiness callbacks, and send/recv lengths.
- Important symbols/configuration: symbolic enum export/mapping for families, inet protocols, TCP states, and socket memory kind; `inet_sock_set_state` and `inet_sk_error_report` capture both IPv4 and IPv6 address forms using `TP_STORE_ADDRS`; `sock_msg_length` class interprets `ret` differently for normal I/O vs `MSG_PEEK`.
- Dependencies/integration/risk/study notes: depends on `sock`, `inet_sock`, IPv6 helpers, and `trace/events/net_probe_common.h`; integrates across TCP/SCTP/MPTCP inet sockets. Visible limitation: family/protocol symbolic maps are intentionally narrow and only cover the explicitly listed constants.

## `sources/bpf-next/include/trace/events/sof.h`
- Purpose: traces Sound Open Firmware widget lifecycle and runtime stream position/config events.
- Important symbols/configuration: `sof_widget_template` underlies `sof_widget_setup` and `sof_widget_free`; other events expose IPC3 period positions, PCM pointer updates, IPC RX notifications, and IPC4 firmware config key/value pairs.
- Dependencies/integration/risk/study notes: depends on SOF core/audio structs from `sound/soc/sof`; uses device names as the primary human-readable correlation key. Integration is mainly with audio pipeline bring-up and stream diagnostics rather than low-level transport tracing.

## `sources/bpf-next/include/trace/events/sof_intel.h`
- Purpose: Intel-specific SOF tracepoints around HDA IRQs, firmware IPCs, D0I3C power-state register updates, and DSP PCM/stream status.
- Important symbols/configuration: `sof_intel_ipc_firmware_template` generates both firmware response and initiated events; other events log IRQ source/status, HDA stream index/position, and DSP stream IRQ checks.
- Dependencies/integration/risk/study notes: depends on Intel HDA and SOF device structures; complements `sof.h` by instrumenting platform transport/control details. Useful study angle is pairing these with the generic SOF events to follow firmware command/interrupt causality.

## `sources/bpf-next/include/trace/events/spi-mem.h`
- Purpose: traces high-level SPI memory operations, capturing opcode/address/dummy phases at start and inbound data at completion.
- Important symbols/configuration: `TRACE_SYSTEM_VAR spi_mem` avoids hyphen issues; `spi_mem_start_op` serializes command, address bytes, and dummy cycles into a dynamic `op` buffer and captures up to 64 outbound data bytes, bus widths, DTR flags, data length, and effective max frequency; `spi_mem_stop_op` captures up to 64 inbound bytes.
- Dependencies/integration/risk/study notes: depends on `struct spi_mem_op` semantics including `cmd`, `addr`, `dummy`, and `data` substructures. The capped payload copies keep trace size bounded, so full transfers larger than 64 bytes are only partially visible.

## `sources/bpf-next/include/trace/events/spi.h`
- Purpose: general SPI controller/device/message/transfer tracing for setup, chip-select changes, message lifecycle, and per-transfer byte snapshots.
- Important symbols/configuration: event classes `spi_controller`, `spi_message`, and `spi_transfer`; helper macros `spi_valid_txbuf`/`spi_valid_rxbuf` suppress dummy controller buffers; transfer events copy up to 64 bytes of valid TX/RX payload.
- Dependencies/integration/risk/study notes: depends on SPI core structs and chipselect helpers. Visible issue: the include guard closes with `#endif /* _TRACE_POWER_H */`, which is just a mislabeled comment, not a functional bug. Study the message vs transfer layers separately: one traces queueing/completion, the other actual data segments.

## `sources/bpf-next/include/trace/events/spmi.h`
- Purpose: traces SPMI bus read/write command boundaries and payload bytes.
- Important symbols/configuration: paired `*_begin` / `*_end` events for writes and reads record opcode, slave ID, 16-bit address, result, and copied payload bytes; `spmi_cmd` covers command-only operations.
- Dependencies/integration/risk/study notes: depends on SPMI opcode/addressing conventions from `linux/spmi.h`; integration is near the bus core rather than device drivers. Because payloads are copied exactly, this is strong for register-level debugging.

## `sources/bpf-next/include/trace/events/sunrpc.h`
- Purpose: very broad SunRPC client/server transport tracing: XDR buffers, client creation/lifetime, task states, replies/errors, socket/xprt state, rpcbind registration, svc request/xprt lifecycle, deferred requests, and RPC-over-TLS status.
- Important symbols/configuration: extensive use of event classes and local symbolic exports (`TRACE_DEFINE_ENUM`, `EM`/`EMe` tables, `show_*` helpers); address/endpoint helper macros (`SVC_RQST_ENDPOINT_*`, `SVC_XPRT_ENDPOINT_*`) standardize server/client socket capture; many events key off task IDs, client IDs, XIDs, and transport address strings.
- Dependencies/integration/risk/study notes: depends on a wide slice of SunRPC internals (`rpc_task`, `rpc_clnt`, `rpc_xprt`, `svc_rqst`, `sock_xprt`, XDR structs, misc macros from `trace/misc/sunrpc.h` and `net_probe_common.h`). This file is observability-critical but tightly coupled to internal struct layouts. Visible oddity: `TRACE_DEFINE_ENUM(RPC_XPRTSEC_TLS_ANON)` is not present although `rpc_show_xprtsec_policy()` prints it, so that enum export may rely on headers outside this snippet.

## `sources/bpf-next/include/trace/events/sunvnet.h`
- Purpose: traces Sun virtual network receive/ack/trigger activity with small integer state payloads.
- Important symbols/configuration: `vnet_rx_one`, `vnet_rx_stopped_ack`, `vnet_tx_trigger`, `vnet_skip_tx_trigger`, plus a shared `vnet_tx_stopped_ack_template` used for three transmit-side stopped-ack variants.
- Dependencies/integration/risk/study notes: depends only on generic tracepoint support in this header, so higher-level semantics live entirely in emitters elsewhere. Visible issue: the closing comment says `_TRACE_SOCK_H`, which is only a comment mismatch.

## `sources/bpf-next/include/trace/events/swiotlb.h`
- Purpose: single-event header for DMA bounce-buffer visibility in SWIOTLB.
- Important symbols/configuration: `swiotlb_bounced` records device name, effective DMA mask, bounced DMA address, size, and whether the bounce was forced via `is_swiotlb_force_bounce(dev)`.
- Dependencies/integration/risk/study notes: depends on device DMA metadata and SWIOTLB policy helpers. This is a small but important tracepoint for diagnosing why devices fall back to bounce buffering.

## `sources/bpf-next/include/trace/events/syscalls.h`
- Purpose: raw syscall entry/exit tracepoints for architectures that support syscall tracepoints.
- Important symbols/configuration: guarded by `CONFIG_HAVE_SYSCALL_TRACEPOINTS`; `sys_enter` captures syscall ID plus six raw arguments using `syscall_get_arguments()`, and `sys_exit` captures syscall number plus return value. Both are marked with `TRACE_EVENT_FL_CAP_ANY`.
- Dependencies/integration/risk/study notes: depends on arch `pt_regs` and syscall helpers from `<asm/ptrace.h>` / `<asm/syscall.h>`. Integration is intentionally raw and ABI-facing, so arguments are untyped machine values rather than decoded per-syscall fields.

## `sources/bpf-next/include/trace/events/target.h`
- Purpose: traces SCSI target-core command sequencing and completion from the target side.
- Important symbols/configuration: large symbolic decoders for SCSI opcodes, SAM task attributes, and SCSI status; `target_sequencer_start` and `target_cmd_complete` capture LUN, tag, opcode, CDB, data length, control byte, initiator name, and on check condition up to 18 bytes of sense data.
- Dependencies/integration/risk/study notes: depends on target-core `se_cmd` and SCSI protocol helpers. It is effectively a mirror of initiator-side SCSI observability but focused on target execution/results, making it useful for end-to-end command correlation.

## `sources/bpf-next/include/trace/events/task.h`
- Purpose: traces generic task creation, rename, and unknown `prctl()` usage.
- Important symbols/configuration: `task_newtask` logs PID, `comm`, clone flags, and `oom_score_adj`; `task_rename` logs old/new names and OOM score adjustment; `task_prctl_unknown` captures unsupported option and raw arguments.
- Dependencies/integration/risk/study notes: depends on `task_struct` and signal state. Visible risk: `task_rename` uses `entry->oldcomm` / `entry->newcomm` instead of `__entry->...` in `TP_fast_assign`, which looks like a real typo in the tracepoint body and would not match the rest of the tracepoint API usage shown here.
