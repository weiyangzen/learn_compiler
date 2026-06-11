# Research: sources/bpf-next/kernel/extable.c

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/extable.c`
Purpose: exception-table management and kernel-text address classification helpers.

Important symbols/configuration:
- `text_mutex`: global serialization for text patching and related modifications.
- `main_extable_sort_needed`, `sort_main_extable()`: boot-time sorting of built-in exception table if build tooling did not pre-sort it.
- `search_kernel_exception_table()` and `search_exception_tables()`: lookup across core kernel, modules, and BPF exception tables.
- `core_kernel_text()`, `kernel_text_address()`, `__kernel_text_address()`: classify addresses as executable kernel text, including init text and dynamic code areas.
- Function-descriptor helpers under `CONFIG_HAVE_FUNCTION_DESCRIPTORS`.

Dependencies/integration:
- Ties together extable helpers, module/BPF exception tables, ftrace trampolines, kprobe slots, and RCU/watch-state handling.
- `kernel_text_address()` temporarily enters an NMI-like RCU state when RCU is not watching, because module/BPF/kprobe text queries require RCU protection.

Risks:
- Text classification is broader than core `.text`; mistakes here affect stack unwinding, symbolization, and safety checks around patchable code.
- The RCU-not-watching path is delicate; it compensates for contexts like idle/offline transitions where stack dumps can still occur.

Study notes:
- `search_exception_tables()` is small but important: BPF exception tables are first-class citizens alongside kernel and module extables in this tree.
- The distinction between `core_kernel_text()` and `kernel_text_address()` matters: the latter includes dynamic executable regions outside built-in core text.
