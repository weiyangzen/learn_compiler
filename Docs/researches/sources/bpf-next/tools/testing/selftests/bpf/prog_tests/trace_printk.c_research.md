# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_printk.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_printk.c`
- Purpose: verifies `bpf_trace_printk` behavior, including mutable rodata format string handling, UTF-8 output, invalid format-spec rejection, and actual trace-pipe emission.
- Important symbols: `SEARCHMSG`, `SEARCHMSG_UTF8`, `trace_pipe_cb()`, `serial_test_trace_printk()`, and BSS fields like `trace_printk_ran`, `trace_printk_ret`, `trace_printk_invalid_spec_ret`.
- Dependencies: `trace_printk.lskel.h` and `read_trace_pipe_iter()`.
- Integration role: couples BPF-side helper execution counts with user-space trace buffer scanning.
- Risks: trace pipe is global shared kernel state; stray lines could in principle interfere, though the callback filters by substrings.
- Study notes: the test mutates `skel->rodata->fmt[0]` before load, showing that local skeleton rodata remains writable until load time.
