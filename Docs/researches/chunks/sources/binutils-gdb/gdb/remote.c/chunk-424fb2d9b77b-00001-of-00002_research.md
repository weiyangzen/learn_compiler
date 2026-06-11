## `sources/binutils-gdb/gdb/remote.c` (chunk 1/2)

This chunk is the core of GDB’s Remote Serial Protocol transport/adapter layer. It defines `remote_target`/`extended_remote_target` as `process_stratum_target` implementations, owns per-connection state (`remote_state`), per-architecture register-packet mappings (`remote_arch_state`), and per-target feature negotiation (`remote_features`). The visible code covers startup/handshake, packet capability tracking, thread/process discovery, stop-notification queueing, attach/detach flows, resume/interrupt handling, and much of the legacy/new protocol compatibility surface.

Important symbols and configuration:
- `remote_state`: live connection state, packet buffer, async event handler token, serial descriptor, last-selected threads, no-ack/extended mode flags, stop reply queue, thread-option support, readahead cache, and pending Ctrl-C bookkeeping.
- `remote_features`: per-target packet enable/disable/autodetect state plus memory read/write packet sizing policy. `packet_ok` updates feature support based on replies.
- `remote_arch_state` / `packet_reg`: architecture-specific mapping between GDB register numbers and remote `g`/`G`/`p`/`P` packet layout.
- Large `PACKET_*` enum plus `remote_protocol_features[]`: central protocol capability registry for `qSupported` negotiation.
- `remote_per_progspace`: tracks `remote exec-file` plus source provenance (`DEFAULT_VALUE`, `VALUE_FROM_REMOTE`, `VALUE_FROM_GDB`, `UNSET_VALUE`).
- User-facing config in this chunk includes interrupt mode (`Ctrl-C`, `BREAK`, `BREAK-g`), memory packet sizes, per-packet enable/disable settings, and remote packet debug truncation.

Dependencies and integration role:
- Strong coupling to GDB core subsystems: inferiors/threads, target descriptions, regcache, symfiles/objfiles, solib loading, tracepoints, btrace, memory maps, async event loop, serial transport, XML parsing, and remote notification parsing.
- `start_remote_1` is the main integration path: open serial, negotiate `qSupported`, probe `vCont`, possibly enable no-ack, fetch remote exec/args, set non-stop/all-stop mode, load target description, update address spaces, discover inferiors/threads, parse initial stop state, then hand back to common infrun logic.
- Thread enumeration is multi-strategy and backwards compatible: preferred `qXfer:threads:read` XML, then `qfThreadInfo`/`qsThreadInfo`, then deprecated `qL`.
- Resume path supports both legacy `c/s/C/S` with `Hc` and modern `vCont`, including non-stop vCont coalescing via per-thread resume state and `vcont_builder`.

Risks visible in this chunk:
- Parsing/state complexity is very high: packet replies mutate feature flags, thread lists, inferior lists, async queues, and current-thread selection in tightly ordered flows.
- Legacy compatibility paths are intentionally loose in places. `threadmatch` currently always returns `1` with a comment saying things are broken, so old thread-info/list echo validation is effectively disabled.
- `packet_reg_from_regnum` uses `if (regnum < 0 && regnum >= gdbarch_num_regs (gdbarch))`, which looks like an impossible bounds check and may be a latent bug if this helper is relied on elsewhere.
- Buffer lifetime/resize hazards are explicitly called out: `get_remote_state()` forces arch-state initialization because it may reallocate `rs->buf`; many functions depend on not holding stale pointers.
- Async/non-stop handling is subtle: pending `%Stop` notifications, phony stop replies for threads not yet remotely resumed, wildcard `vCont` suppression, and Ctrl-C deferral all guard against protocol races.
- `remote_parse_stop_reply` is mid-function at chunk end, so stop-reply parsing behavior is only partially visible here.

Study notes:
- Read this file as layered state machines: transport (`putpkt/getpkt/read_frame`), feature negotiation (`qSupported`), execution control (`resume/commit_resumed/interrupt/stop`), and thread/inferior discovery.
- The startup path `open_1 -> start_remote -> start_remote_1` is the best entry point for understanding ordering constraints.
- For thread handling, follow `update_thread_list`, `remote_notice_new_inferior`, `remote_add_inferior`, `remote_add_thread`, and `remote_current_thread`.
- For non-stop behavior, focus on `stop_reply_queue`, notification client `notif_client_stop`, `commit_resumed`, and wildcard-vCont suppression logic.
- For ABI/register concerns, `map_regcache_remote_table` and `remote_arch_state` show how architecture register layouts are projected into remote packet formats.
