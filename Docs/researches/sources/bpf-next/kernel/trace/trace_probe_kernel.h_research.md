# Research: sources/bpf-next/kernel/trace/trace_probe_kernel.h

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_probe_kernel.h`
Purpose: kernel/user memory helpers for probe fetch execution, especially string-length discovery, string copy, and fault-tolerant memory reads.

Important symbols/configuration: `fetch_store_strlen[_user]()`, `fetch_store_string[_user]()`, `probe_mem_read[_user]()`, and `set_data_loc()`; `CONFIG_ARCH_HAS_NON_OVERLAPPING_ADDRESS_SPACE` changes whether low addresses are treated as userspace and redirected to user-safe helpers.

Dependencies/integration: depends on `trace_probe.h` definitions like `MAX_STRING_SIZE`, `make_data_loc()`, and `get_loc_data()`. Intended to be included by probe-specific runtime code that instantiates `trace_probe_tmpl.h`.

Risks: address-space heuristics depend on `TASK_SIZE`; mixed kernel/user addressing on unusual architectures is sensitive. String helpers rely on caller-populated `u32` data_loc headers.

Study notes: this file is runtime-only support, not parsing. It pairs with string/deref store ops emitted by `trace_probe.c`.
