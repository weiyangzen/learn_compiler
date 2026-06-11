# Research: sources/bpf-next/include/linux/seq_buf.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seq_buf.h`
- Purpose: bounded string/binary formatting helper for incremental writes into caller-owned buffers, commonly used in tracing/debug code.
- Important symbols/configuration: `struct seq_buf` tracks buffer, size, and current len; inline helpers manage clear/init/overflow/state queries, raw buffer acquisition via `seq_buf_get_buf()`, commit/pop/string finalization, and many formatted output externs (`seq_buf_printf`, `seq_buf_putmem_hex`, `seq_buf_hex_dump`, etc.). Overflow is represented by `len > size`.
- Dependencies/integration/risk/study notes: depends on `seq_file` for bridging output, plus `BUG/WARN` and min/max helpers. Risks are explicit overflow state encoding, caller responsibility around `seq_buf_get_buf()`/`seq_buf_commit()`, and `seq_buf_str()` mutating the last byte for termination. Study the overflow contract first; it differs from simple truncating string builders.
