# Research: sources/binutils-gdb/gdb/remote.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/remote.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/remote.c/chunk-424fb2d9b77b-00001-of-00002_research.md` |
| 2 | 262144-513265 | `Docs/researches/chunks/sources/binutils-gdb/gdb/remote.c/chunk-424fb2d9b77b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-424fb2d9b77b-00001-of-00002`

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

### Chunk 2: `chunk-424fb2d9b77b-00002-of-00002`

## `sources/binutils-gdb/gdb/remote.c` (partial chunk)

**Purpose**
This chunk is the core of GDB’s remote serial protocol execution path. It handles stop-reply parsing, async/non-stop waiting, register and memory transfer, packet framing/checksums, remote process control, break/watchpoint operations, host file I/O, tracing/branch tracing, memory tagging, and CLI/config registration for remote protocol features.

**Important symbols and configuration**
- Stop/event handling:
  - `remote_target::remote_notif_get_pending_events`, `process_stop_reply`, `select_thread_for_ambiguous_stop_reply`
  - `wait_ns`, `wait_as`, `wait`
  - Tracks pending notifications, queued stop replies, expedited registers, per-thread stop metadata.
- Register transfer:
  - `fetch_register_using_p`, `send_g_packet`, `process_g_packet`, `fetch_registers`, `store_register_using_P`, `store_registers_using_G`
  - Uses `remote_arch_state`, `packet_reg`, `regcache`, and adaptive `g`-packet sizing.
- Memory transfer:
  - `remote_write_bytes_aux`, `remote_write_bytes`, `remote_read_bytes_1`, `remote_read_bytes`
  - Supports binary `X/x` and hex `M/m` packets, address masking via `remote_address_masked`, readonly traceframe fallbacks, and qXfer object transfer via `remote_read_qxfer` / `remote_write_qxfer`.
- Packet transport:
  - `putpkt_binary`, `getpkt`, `read_frame`, `skip_frame`, `readchar`, `remote_serial_write`
  - Implements framing (`$...#csum`), ACK/NAK/no-ack mode, run-length decoding, notification interleaving, watchdog timeout, and disconnect handling.
- Remote execution/lifecycle:
  - `kill`, `remote_vkill`, `remote_kill_k`, `mourn_inferior`
  - Extended remote helpers: `extended_remote_run`, `extended_remote_disable_randomization`, environment/cwd setup, exec-file selection.
- Breakpoints/watchpoints:
  - `insert_breakpoint`, `remove_breakpoint`, `insert_watchpoint`, `remove_watchpoint`, `insert_hw_breakpoint`, `remove_hw_breakpoint`
  - Uses `Z/z` packets, optional target-side conditions/commands, and hardware limit tunables.
- Host I/O:
  - `remote_hostio_*`, `fileio_*`, `remote_file_put/get/delete`
  - `readahead_cache` caches `pread` data; `scoped_remote_fd` ensures remote fd cleanup.
- Tracing and branch tracing:
  - Tracepoints: `download_tracepoint`, `trace_start/stop`, `get_trace_status`, `trace_find`, `save_trace_data`
  - Branch trace: XML parsers for `btrace` / `btrace-conf`, `enable_btrace`, `read_btrace`, `btrace_sync_conf`
- Memory tagging:
  - `fetch_memtags`, `store_memtags`, `is_address_tagged`
  - Packet builders/parsers: `create_fetch_memtags_request`, `create_store_memtags_request`, `check_is_address_tagged_reply`.
- Config/tunables registered in `INIT_GDB_FILE(remote)`:
  - packet enable/disable knobs (`add_packet_config_cmd`)
  - `remoteaddresssize`, `remotetimeout`, `watchdog`
  - memory read/write packet sizes
  - hardware breakpoint/watchpoint limits
  - range stepping, remote debug, packet display limits, remote file commands.

**Dependencies**
- Heavy dependence on GDB core abstractions: `remote_state`, `gdbarch`, `regcache`, `thread_info`, `inferior`, `target_waitstatus`, `ptid_t`, `packet_result`, `current_program_space`.
- Uses protocol feature negotiation through `m_features.packet_support(...)` / `packet_ok(...)`.
- XML parsing is conditional on `HAVE_LIBEXPAT`; PT branch tracing usefulness also depends on `HAVE_LIBIPT`.
- Integrates with event loop/async layer through serial async handlers and notification tokens.

**Integration role**
- This file is the remote target backend implementation behind `target remote` / `target extended-remote`.
- It bridges high-level debugger operations to RSP packets and translates packet replies back into GDB thread/process/register/memory state.
- The `INIT_GDB_FILE(remote)` block exposes the backend’s capabilities to CLI maintenance, configuration, and debugging commands.

**Risks and sharp edges**
- Ambiguous stop replies are guessed via first resumed thread/process; warning is only emitted once and can still miss races.
- Packet-size arithmetic is delicate throughout memory/qXfer/trace code; many paths rely on precise header/payload budgeting.
- `g` packet handling mutates architecture register expectations based on observed reply length; malformed stubs can cause partial-register edge cases.
- Async/non-stop notification handling is race-sensitive; this chunk explicitly works around reply/notification interleaving.
- Host I/O silently depends on packet support probing and remote filesystem semantics; `filesystem_is_local` has compatibility heuristics.
- Several fallback paths intentionally ignore unsupported packets and degrade behavior instead of failing hard, which is good for compatibility but can hide target bugs.

**Study notes**
- Read this chunk in layers:
  1. Transport: `putpkt_binary`, `getpkt`, `read_frame`
  2. Stop/wait flow: `wait_*`, `process_stop_reply`
  3. Data movement: register and memory helpers
  4. Control operations: kill/run/breakpoint/watchpoint
  5. Higher-level services: qXfer, hostio, tracing, btrace, memtags
  6. Initialization: `INIT_GDB_FILE(remote)`
- `m_features` is the central policy object: most behavior is gated by per-packet negotiated support.
- `remote_state` is the shared mutable session state: buffers, async flags, pending notifications, queueing, tracing config, and file I/O cache all live there.
