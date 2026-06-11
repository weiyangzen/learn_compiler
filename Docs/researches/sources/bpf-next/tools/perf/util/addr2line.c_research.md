# Research: sources/bpf-next/tools/perf/util/addr2line.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/util/addr2line.c`
Purpose: persistent `addr2line` subprocess management and parsing for source-file/line and inline-frame resolution.

Important symbols/configuration: `cmd__addr2line`, subprocess lifecycle helpers, `cmd_addr2line_configure()` to distinguish GNU binutils vs LLVM output style, `read_addr2line_record()`, `inline_list__append_record()`, and `dso__free_a2l()`. It uses a sentinel `",\n"` request to delimit multi-record output.

Dependencies/integration: depends on `struct dso` storing an `addr2line` child process, `symbol_conf.addr2line_*`, `io` buffered reads, inline-node/srcline helpers, and `subcmd/run-command`.

Risks: parser is stateful and subtle; style detection is cached globally, so mixed addr2line implementations in one process would be problematic; SIGPIPE is globally ignored after successful setup; EOF triggers subprocess cleanup/reset.

Study notes: this file is worth careful study because it handles both streaming protocol quirks and inline unwinding limits (`MAX_INLINE_NEST`).
