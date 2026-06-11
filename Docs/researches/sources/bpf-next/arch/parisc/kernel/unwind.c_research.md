# Research: sources/bpf-next/arch/parisc/kernel/unwind.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/unwind.c`
- Purpose/integration: Kernel stack unwinder backed by `.unwind` tables plus heuristic fallback paths, used by stacktrace, wchan lookup, and trap/oops reporting.
- Key symbols/deps/risks/study notes: `unwind_init()`, `unwind_table_add/remove()`, `unwind_frame_init*()`, `unwind_once()`, `return_address()` depend on linker-provided unwind sections, module unwind tables, task stack layout, and several hard-coded special frames (`handle_interruption`, `intr_return`, `_switch_to`, etc.). The blind fallback path is explicitly weak for module frames and missing unwind info, so reliability depends heavily on correct unwind metadata.
