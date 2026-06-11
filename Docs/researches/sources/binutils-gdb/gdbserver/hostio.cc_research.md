# Research: sources/binutils-gdb/gdbserver/hostio.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/hostio.cc`
- Implements remote `vFile:*` host-I/O packets: open/close, pread/pwrite, stat/lstat/fstat, unlink, readlink, and filesystem selection (`setfs`).
- Important parsing helpers: `require_filename` decodes hex-encoded pathnames with `HOSTIO_PATH_MAX` bounds, `require_int` parses hex integers with overflow checks, `require_data` unescapes binary packet payloads, and `require_valid_fd` constrains operations to descriptors gdbserver opened itself.
- Depends on `gdbsupport/fileio.h` conversion helpers between remote fileio protocol and host errno/flags/modes, plus `the_target` multifs hooks for operations scoped to an inferior filesystem namespace.
- Integration role: packet dispatcher `handle_vFile` mutates the incoming packet buffer into protocol replies (`F...`) and optionally returns adjusted packet lengths for replies containing escaped binary data.
- Risks/study notes: `open_fds` is process-global, not obviously per-GDB-connection except for `hostio_fs_pid` reset in `hostio_handle_new_gdb_connection`; partial reply handling is careful for `pread` but hard-fails for oversized structured replies like `stat`; parsing assumes hex fields are comma-delimited and rejects overflow aggressively.
