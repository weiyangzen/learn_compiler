# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/fileio-packets.py

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/fileio-packets.py`
Purpose: GDB Python-side helpers for remote `vFile:stat`/`vFile:lstat` tests against gdbserver. Important symbols: `hex_encode`, `unescape_remote_data`, `decode_stat_reply`, `remote_lstat`, `remote_stat`, `stat_result_to_dict`, `check_lstat`, `check_stat`; dependencies are `gdb.RemoteTargetConnection`, `os`, `stat`, and a shared filesystem view between GDB and gdbserver. Risks/study notes: `hex_encode` is ASCII-only, `decode_stat_reply` hard-codes the `F40;` prefix and 68-byte reply shape, defaults to big-endian, and indexes `buf[0]` without a pre-length guard, so it is deliberately test-focused rather than defensive.
