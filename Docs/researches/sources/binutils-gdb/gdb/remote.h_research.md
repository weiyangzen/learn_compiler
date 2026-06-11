# Research: sources/binutils-gdb/gdb/remote.h

Source group: `group-000348-6c35ba7bdb22`
Grouped report: `Docs/researches/groups/group-000348-6c35ba7bdb22_research.md`

## `sources/binutils-gdb/gdb/remote.h`
- Purpose: public interface for GDB remote-target packet transport and related helpers. It exposes the basic send/receive packet API, remote file-transfer entry points, notification plumbing, and a callback abstraction for packet tracing or transformation.
- Important symbols: `remote_debug` gates debug output; `remote_debug_printf*` and `REMOTE_SCOPED_DEBUG_ENTER_EXIT` standardize remote logging; `getpkt`/`putpkt` are the low-level packet I/O primitives; `send_remote_packet_callbacks` defines `sending`/`received` hooks around `send_remote_packet`; `remote_register_number_and_offset`, `remote_register_is_expedited`, and `register_remote_g_packet_guess` tie remote register layout to `gdbarch`/`target_desc`.
- Dependencies/configuration: depends on `remote-notif.h`, forward-declared `remote_target`, `process_stratum_target`, `target_desc`, and `gdbarch`. The callback API uses `gdb::array_view<const char>`, so callers work on transient packet buffers rather than owning strings.
- Integration role: this header is the contract between remote protocol implementation code and the rest of GDB. It connects packet transport, target-description registration, remote file operations, and non-stop notification handling.
- Risks/study notes: `send_remote_packet` explicitly rejects empty payloads and non-remote current targets; callback `received` buffers are not stable after return, so consumers must copy if needed; comments encode packet size assumptions around `putpkt` and debugging null termination, which are ABI-sensitive for packet formatting.
