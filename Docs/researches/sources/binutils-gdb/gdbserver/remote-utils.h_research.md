# Research: sources/binutils-gdb/gdbserver/remote-utils.h

Source group: `group-000410-d2d6f4351385`
Grouped report: `Docs/researches/groups/group-000410-d2d6f4351385_research.md`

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
