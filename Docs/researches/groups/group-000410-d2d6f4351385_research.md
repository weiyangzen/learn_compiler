## `sources/binutils-gdb/gdbserver/remote-utils.cc`
Purpose: core remote-serial-protocol transport/utilities for gdbserver. It owns connection setup/teardown, packet framing/acknowledgement, async input handling, stop-reply construction, packet field decoders, symbol lookup round-trips, and instruction relocation requests.

Important symbols/configuration:
- Connection state: `remote_desc`, `listen_desc`, `remote_is_stdio`, `gdb_connected`, `remote_prepare`, `remote_open`, `remote_close`.
- Async I/O: `enable_async_notification`, `initialize_async_io`, `enable_async_io`, `disable_async_io`, `input_interrupt`, `check_remote_input_interrupt_request`.
- Packet I/O: `putpkt_binary_1`, `putpkt`, `putpkt_notif`, `getpkt`, `readchar`, `try_rle`; supports no-ack mode and notification packets (`%`).
- Thread/process ids: `write_ptid`, `read_ptid`, `hex_or_minus_one`; interoperates with `client_state.multi_process`.
- Stop replies: `prepare_resume_reply` builds `T/S/W/X/w/N` replies with expedited regs, watchpoint addresses, thread/core metadata, library-change marker, fork/vfork/exec/syscall events.
- Memory/search decoders: `decode_m_packet*`, `decode_X_packet`, `decode_xfer_write`, `decode_search_memory_packet`.
- Symbol/tracepoint helpers: `look_up_one_symbol`, `clear_symbol_cache`, `relocate_instruction`, `monitor_output`.

Dependencies:
- Strongly coupled to `server.cc` globals/config (`run_once`, `disable_packet_T`, `disable_packet_Tthread`, `non_stop`, `current_thread`, `handle_serial_event`).
- Uses target-layer hooks through `the_target`, regcache APIs, target descriptions, event loop/timer/file-handler APIs, RSP escape helpers, breakpoint/watchpoint helpers, process/thread lists.

Integration role:
- This is the protocol boundary between GDB and gdbserver internals. `server.cc` dispatches packets, but all low-level framing, checksum, ACK/NAK, interrupt races, and stop-reply formatting live here.
- `look_up_one_symbol` and `relocate_instruction` temporarily re-enter a mini packet loop while waiting for a special reply, allowing memory/vFile traffic during those exchanges.

Risks:
- Many global/static states (`readchar_buf*`, `readchar_callback`, descriptors) make ordering and reconnection logic delicate.
- `decode_*` helpers assume well-formed packet separators; malformed input usually escalates via `fromhex`/`error`.
- `prepare_resume_reply` mixes protocol feature negotiation, target state, and per-thread metadata; easy place for regressions in multi-process/non-stop/watchpoint behavior.
- Symbol lookup mini-loop only handles selected packet classes while waiting; unsupported interleavings could stall or mis-handle future protocol extensions.

Study notes:
- Read alongside `server.cc::process_serial_event` and `handle_target_event` to see full request/reply flow.
- `prepare_resume_reply` is the main reference for how stop events are serialized into RSP.

## `sources/binutils-gdb/gdbserver/remote-utils.h`
Purpose: public interface for `remote-utils.cc`, exposing transport lifecycle, packet I/O, PTID encoding/decoding, packet parsing helpers, symbol lookup, relocation, and monitor output.

Important symbols/configuration:
- `STDIO_CONNECTION_NAME` defines the special stdio transport.
- Packet API: `putpkt`, `putpkt_binary`, `putpkt_notif`, `getpkt`.
- Connection API: `remote_prepare`, `remote_open`, `remote_close`, `gdb_connected`, `remote_connection_is_stdio`.
- Protocol parsing helpers: `decode_address*`, `decode_m_packet*`, `decode_X_packet`, `decode_xfer_write`, `decode_search_memory_packet`.
- Cross-module hooks: `prepare_resume_reply`, `look_up_one_symbol`, `relocate_instruction`.

Dependencies/integration:
- Included by `server.h`, so these utilities are part of the gdbserver core surface.
- Forward-declares `struct sym_cache` usage indirectly via `clear_symbol_cache`.

Risks/study notes:
- Header exposes many low-level parsers directly; callers are responsible for packet-shape prevalidation.
- Best read as the contract layer for `server.cc` packet handlers.

## `sources/binutils-gdb/gdbserver/server.cc`
Purpose: main gdbserver control plane. It parses CLI options, creates/attaches inferiors, runs the event loop, negotiates RSP features, dispatches incoming packets, manages non-stop stop notifications, and coordinates target operations.

Important symbols/configuration:
- Global mode/state: `extended_protocol`, `non_stop`, `run_once`, `report_no_resumed`, `exit_requested`, `response_needed`, `server_waiting`.
- Connection-scoped protocol state: `g_client_state` via `get_client_state()`.
- Notification queue: `vstop_notif`, `notif_stop`, `queue_stop_reply`, `discard_queued_stop_replies`, `in_queued_stop_replies`.
- Packet dispatch: `process_serial_event` handles `q/Q/D/!/H/g/G/m/M/x/X/C/S/c/s/Z/z/k/T/R/v/?`.
- Extended packet handlers: `handle_query`, `handle_general_set`, `handle_v_requests`, `handle_qxfer`, `handle_status`, `handle_detach`, `handle_v_run`, `handle_v_attach`, `handle_v_kill`, `handle_v_cont`.
- qXfer object handlers: auxv, exec-file, features XML, libraries, svr4 libraries, osdata, siginfo, threads XML, traceframe-info, fdpic, btrace, btrace-conf.
- Feature negotiation: `qSupported` reply construction advertises capabilities based on target ops and `client_state`.
- CLI/runtime setup: `captured_main`, `main`, `gdbserver_usage`, `parse_debug_options`, `parse_debug_format_options`.

Dependencies:
- Uses nearly every subsystem shown: remote transport (`remote-utils`), target abstraction (`target.h`), target descriptions (`tdesc`), notifications, breakpoints, tracepoints, host I/O, XML builtins, job control, environment handling, event loop, selftests.
- Relies on many target callbacks (`supports_*`, `read_*`, `qxfer_*`, tracing, btrace, memory tagging, non-stop, monitor commands).

Integration role:
- Central orchestrator between GDB packets and target backend behavior.
- Maintains RSP semantics that are higher-level than raw transport: thread selection, resume semantics, detach/kill policy, qSupported negotiation, monitor command handling, memory-tagging protocol, branch-trace control, reconnection policy.

Risks:
- Very stateful: mixes process lifecycle, transport lifecycle, and per-connection negotiated capabilities.
- Packet handlers mutate global/current-thread state; non-stop vs all-stop paths diverge heavily.
- Several static caches (`handle_qxfer_threads`, `handle_qxfer_traceframe_info`, btrace caches) depend on offset-0 restart semantics.
- Error handling is split between empty replies, `E..` replies, thrown exceptions, and forced exit paths.
- `process_serial_event` is large and protocol-sensitive; adding new packets risks unintended interactions with `response_needed`, `new_packet_len`, or selected-thread invariants.

Study notes:
- Start with `captured_main` for lifecycle, then `process_serial_event`, then `handle_query`/`handle_general_set`/`handle_v_requests`.
- The selftests embedded here document intended memory-tagging parsing/reply formats and a register-cache edge case.

## `sources/binutils-gdb/gdbserver/server.h`
Purpose: umbrella internal header for gdbserver core state and cross-module APIs. It establishes compile-time constants, declares global mode flags, and defines `client_state`.

Important symbols/configuration:
- `PBUFSIZ = 131104`: packet buffer size; also constrains register packet size and IPA command compatibility.
- `STDIO_CONNECTION_NAME` comes from included `remote-utils.h`.
- Global flags declared here: `disable_packet_vCont`, `disable_packet_T`, `run_once`, `non_stop`, `server_waiting`.
- `client_state` fields model negotiated protocol/session behavior: selected threads, feature bits (`multi_process`, fork/vfork/exec/thread events, sw/hw break, noack, transport reliability, memory tagging, error-message support, single-inferior-argument, multiple watchpoint addresses), signal-pass tables, last wait status, traceframe selection, packet buffer.

Dependencies/integration:
- Includes `target.h`, `remote-utils.h`, event-loop types, env/debug/util headers; effectively the shared definition hub for gdbserver modules.
- `client_state` is consumed across `server.cc`, `remote-utils.cc`, and `target.cc`.

Risks/study notes:
- `client_state` has a raw owned buffer allocated in constructor and no visible destructor here; lifetime is effectively process-long for `g_client_state`.
- Many protocol behaviors depend on booleans here rather than explicit state machines; audit these fields when tracing packet negotiation bugs.

## `sources/binutils-gdb/gdbserver/symbol.cc`
Purpose: tiny adapter from generic symbol support to gdbserver’s remote symbol lookup path.

Important symbols/configuration:
- `find_minimal_symbol_address` asserts `objfile == NULL` and delegates to `look_up_one_symbol(name, addr, 1)`.
- Return convention is inverted: it returns `look_up_one_symbol(...) != 1`, so `0` means found/success and nonzero means failure, matching surrounding API expectations.

Dependencies/integration:
- Depends on `gdbsupport/symbol.h` and the `look_up_one_symbol` implementation in `remote-utils.cc`.
- Integrates generic symbol consumers with gdbserver’s `qSymbol`-based remote lookup.

Risks/study notes:
- The forced `objfile == NULL` shows this path does not support objfile-scoped symbol resolution in gdbserver.
- Easy to misread the success convention due to the `!= 1` return.

## `sources/binutils-gdb/gdbserver/target.cc`
Purpose: target-layer glue and default `process_stratum_target` implementations. It binds the active target backend to gdbserver core and supplies shared wrappers for memory, wait, process/thread selection, terminal stubs, and default unsupported operations.

Important symbols/configuration:
- Global backend pointer: `process_stratum_target *the_target`; set by `set_target_ops`.
- Selection helpers: `set_desired_thread`, `set_desired_process` map `client_state.general_thread` to current thread/process.
- Memory wrappers: `read_inferior_memory`, `target_write_memory`, `target_read_memory`, `target_read_uint32`; they apply breakpoint-shadow logic via `check_mem_read`/`check_mem_write`.
- Wait/lifecycle wrappers: `mywait`, `target_wait`, `target_stop_and_wait`, `target_mourn_inferior`, `target_continue[_no_signal]`, `kill_inferior`.
- Formatting: `target_pid_to_str`.
- Default virtual methods on `process_stratum_target` mostly return `false`/`0`/unsupported or `gdb_assert_not_reached`.

Dependencies:
- Uses `server.h` session state, tracepoint/hostio hooks, `gdb_agent_about_to_close`, break-memory helpers, current process/thread globals.
- Serves as common code for platform-specific target subclasses defined elsewhere.

Integration role:
- Defines the contract that `server.cc` and `remote-utils.cc` depend on when querying capabilities or performing process/register/memory actions.
- `mywait` additionally normalizes `TARGET_WAITKIND_LOADED` into a stopped event and emits user-facing exit diagnostics unless transport is stdio.

Risks:
- Behavior depends on `client_state.general_thread`; stale thread selection can degrade many commands.
- Default methods often assert instead of failing gracefully if callers skip capability checks.
- `target_write_memory` special-cases zero-length writes because GDB probes `X` packet support that way; this is protocol-sensitive glue.

Study notes:
- Treat `process_stratum_target` as the backend ABI for gdbserver ports.
- Cross-check callers’ `supports_*` guards before invoking target methods that default to assertions.

## `sources/binutils-gdb/gdbserver/target.h`
Purpose: defines the abstract target backend interface and related helper macros/types used by gdbserver core.

Important symbols/configuration:
- `thread_resume`: per-thread resume action descriptor with `thread`, `kind`, `sig`, and optional step range.
- `process_stratum_target`: large virtual interface covering process control, wait/resume, registers, memory, breakpoints/watchpoints, tracepoints, qXfer features, non-stop, multi-process, memory tagging, branch tracing, thread metadata, filesystem view, and more.
- Macro wrappers like `target_create_inferior`, `myattach`, `target_supports_*`, `target_pause_all`, `target_install_fast_tracepoint_jump_pad` provide a C-style façade over `the_target`.
- Shared helper declarations: `read_inferior_memory`, `set_desired_thread`, `set_desired_process`, `mywait`, `target_pid_to_str`.

Dependencies/integration:
- Included by most gdbserver core files; this is the main backend contract surface.
- Couples to many other subsystems: breakpoint manager, tracepoints, regcache, waitstatus/resume enums, byte vectors, filesystem/stat.

Risks/study notes:
- The interface is broad; backend implementations must be careful to advertise `supports_*` consistently with implemented methods.
- Macro wrappers obscure call sites slightly; debugging often requires mapping macro to virtual method.

## `sources/binutils-gdb/gdbserver/tdesc.cc`
Purpose: target-description construction and serialization support for gdbserver. It materializes register layouts from XML-like feature objects, manages expedited registers, and provides lazy generation of `target.xml`.

Important symbols/configuration:
- `init_target_desc` flattens `features/registers` into `target_desc.reg_defs`, computes `registers_size`, asserts register packet fits `PBUFSIZ`, loads expedited register names, and records OSABI.
- `target_desc::operator==` compares register defs and expedited register ordering/content.
- `current_target_desc` returns current process description or a static empty default.
- XML generation: `tdesc_get_features_xml` lazily renders XML via `print_xml_feature` and caches it in `xmltarget`.
- Metadata helpers: `set_tdesc_architecture`, `set_tdesc_osabi`, `tdesc_architecture_name`, `tdesc_osabi_name`, `copy_target_description`, `tdesc_create_feature`, `tdesc_contains_feature`.

Dependencies:
- Uses `regdef.h`, generic `gdbsupport/tdesc.h` visitor infrastructure, OSABI naming, current thread/process globals, and `PBUFSIZ` from server config.

Integration role:
- Supplies the register schema that regcache and `prepare_resume_reply` expedited-register logic depend on.
- Also backs `qXfer:features:read` via `server.cc::get_features_xml`.

Risks:
- Register-number handling assumes monotonically increasing or zero regnums; malformed target descriptions trip assertions.
- `xmltarget` is mutable cached state attached to `target_desc`; callers must treat descriptions as long-lived objects.
- `current_target_desc` returning an empty default means some codepaths must tolerate missing architecture/register metadata before a thread exists.

Study notes:
- `init_target_desc` is the key bridge from structured target feature definitions to flat register layouts used on the wire.

## `sources/binutils-gdb/gdbserver/tdesc.h`
Purpose: gdbserver-side extension of generic target-description types, adding register layout, expedited-register metadata, cached XML, and architecture/OSABI fields.

Important symbols/configuration:
- `struct target_desc final : tdesc_element` with:
  - `reg_defs`
  - `registers_size`
  - `features`
  - non-IPA-only fields: `expedite_regs`, `xmltarget`, `arch`, `osabi`
- Public APIs: `copy_target_description`, `init_target_desc`, `current_target_desc`, `tdesc_contains_feature`.

Dependencies/integration:
- Wraps generic `gdbsupport/tdesc.h` with gdbserver-specific register representation (`regdef.h`) and OSABI support.
- Consumed by regcache, stop-reply building, and qXfer feature XML serving.

Risks/study notes:
- `xmltarget` cache can either hold literal XML prefixed by `@` or a filename indirection, so callers must use `tdesc_get_features_xml` rather than reading raw state.
- `registers_size` and `expedite_regs` are central for on-wire register packet correctness.
