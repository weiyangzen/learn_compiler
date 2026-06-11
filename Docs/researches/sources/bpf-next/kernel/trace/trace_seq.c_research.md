# Research: sources/bpf-next/kernel/trace/trace_seq.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_seq.c`
Purpose: implementation of `trace_seq`, a transactional formatting buffer used widely by tracing code for staged output before copying to seq_file or userspace.

Important symbols/configuration: `trace_print_seq()`, `trace_seq_printf()/vprintf()/bprintf()`, `trace_seq_puts()/putc()/putmem()/putmem_hex()`, `trace_seq_path()`, `trace_seq_to_user()`, `trace_seq_hex_dump()`, and `trace_seq_acquire()`. The common pattern saves `seq.len`, writes, and rolls back on overflow while setting `s->full`.

Dependencies/integration: wraps `seq_buf` and seq_file helpers from generic kernel infrastructure. Exported symbols are consumed throughout tracing code, including probe print functions and remote tracing.

Risks: semantics intentionally avoid partial writes, so callers must check overflow state or boolean return values. `trace_seq_acquire()` assumes caller knows exact length to commit and only warns on insufficient space.

Study notes: this is output infrastructure, not tracing policy. The rollback-on-overflow behavior is the key contract.
