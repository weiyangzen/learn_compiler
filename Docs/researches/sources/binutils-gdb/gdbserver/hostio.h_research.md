# Research: sources/binutils-gdb/gdbserver/hostio.h

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/hostio.h`
- Small interface for host-I/O packet handling.
- Exposes `hostio_handle_new_gdb_connection()` for per-connection reset and `handle_vFile(char *, int, int *)` as the packet dispatcher.
- Integration role: lets the main remote protocol engine route `vFile:*` packets into a dedicated implementation module.
- Risks/study notes: API is buffer-mutation based; callers must provide writable packet storage and track `new_packet_len` when handlers emit binary/escaped payloads.
