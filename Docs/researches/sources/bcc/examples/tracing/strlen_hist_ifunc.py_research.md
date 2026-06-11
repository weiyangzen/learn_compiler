# Research: sources/bcc/examples/tracing/strlen_hist_ifunc.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/strlen_hist_ifunc.py`
Purpose: IFUNC-aware variant of the `strlen` histogram that first discovers the actual resolved implementation address, then attaches a uretprobe by offset. It handles libc builds where `strlen` is a GNU indirect function.

Important symbols/configuration: `get_indirect_function_sym()` calls `lib.bcc_resolve_symname()` with `use_symbol_type = STT_GNU_IFUNC`; `find_impl_func_offset()` temporarily installs entry/return probes to capture resolver IP and returned implementation address. Final tracing reuses `HIST_BPF_TEXT` and attaches by `addr=impl_func_offset`.

Dependencies/integration/risk/study notes: integration spans Python `ctypes`, libbcc symbol APIs, perf buffers, and BCC uprobes; it is one of the more ABI-sensitive examples. Global mutable state (`resolv_func_addr`, `impl_func_addr`) and “wait for first call” logic mean the script stalls until the symbol is exercised.
