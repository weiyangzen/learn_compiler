# Research: sources/bpf-next/tools/perf/util/print_binary.h

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/print_binary.h`
Header for the binary printer utility. It defines the printer opcode enum, callback type, exported `binary__fprintf()`, a `print_binary()` stdout convenience wrapper, and `is_printable_array()`. Integration role: separates traversal logic from formatting policy, which keeps hexdump-like users lightweight. Study note: consumers implement the rendering state machine by switching on `enum binary_printer_ops`.
