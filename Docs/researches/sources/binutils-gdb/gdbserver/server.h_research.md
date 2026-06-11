# Research: sources/binutils-gdb/gdbserver/server.h

Source group: `group-000410-d2d6f4351385`
Grouped report: `Docs/researches/groups/group-000410-d2d6f4351385_research.md`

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
