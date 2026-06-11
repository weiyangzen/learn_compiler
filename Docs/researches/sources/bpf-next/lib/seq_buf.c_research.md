# Research: sources/bpf-next/lib/seq_buf.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/seq_buf.c`
- Purpose: bounded sequential buffer writer, similar to `seq_file` but usable as an in-memory formatting scratchpad.
- Important symbols: `seq_buf_vprintf()/printf()`, `seq_buf_puts()/putc()/putmem()/putmem_hex()`, `seq_buf_path()`, `seq_buf_to_user()`, `seq_buf_hex_dump()`, and `seq_buf_do_printk()`. Overflow is tracked via `seq_buf_set_overflow()`.
- Dependencies/config: uses `vsnprintf`, `bstr_printf` under `CONFIG_BINARY_PRINTF`, VFS path helpers (`d_path`, `mangle_path`), `copy_to_user`, and `hex_dump_to_buffer`.
- Integration role: utility layer for tracing, debug output, proc/sysfs style formatting, and safe deferred string assembly without open-coded buffer arithmetic.
- Risks: APIs intentionally preserve NUL-termination expectations inconsistently across helpers; callers must check overflow state or return `-1`. `seq_buf_putc()` only checks one byte of capacity, so string-style consumers still rely on higher-level NUL management.
- Study notes: the file is mostly thin wrappers around “format/copy if space remains” logic. Focus on how `s->len` is advanced and how helpers distinguish raw byte content versus string content.
