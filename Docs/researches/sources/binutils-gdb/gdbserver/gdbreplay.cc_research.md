# Research: sources/binutils-gdb/gdbserver/gdbreplay.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/gdbreplay.cc`
- Standalone program that replays GDB remote protocol traffic from a logfile to a live GDB connection.
- Important functions: `remote_open` listens on `HOST:PORT` (or uses stdio on non-Windows), `logchar` decodes escaped logfile characters, `expect` validates incoming GDB traffic against log contents, `play` recalculates packet checksums and sends logged replies, and `captured_main` drives option parsing and replay loop.
- Depends on generated `config.h`, GDB support networking/RSP helpers (`parse_connection_spec`, `fromhex`, `tohex`, `scoped_free_addrinfo`, `gdb_exception`), socket APIs, and optional Win32 socket setup.
- Integration role: debugging/diagnostics companion to gdbserver rather than the server itself; reproduces packet traces created by GDB’s `set remotelogfile`.
- Risks/study notes: replay is line-format sensitive and aborts on sync mismatches; `play` rewrites checksums from payload instead of trusting logfile values; TCP path mutates the resolved listen address to `INADDR_ANY`/`in6addr_any`, so host portion is used for parsing/port resolution, not as a bind target.
