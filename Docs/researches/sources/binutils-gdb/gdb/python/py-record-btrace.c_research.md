# Research: sources/binutils-gdb/gdb/python/py-record-btrace.c

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-record-btrace.c`
- Purpose: implements Python access to branch-trace recordings: recorded instructions, function segments, auxiliary/PT data, replay position, and history list behavior.
- Important symbols: `btpy_list_object` models lazily indexed/sliced btrace lists; `btrace_insn_from_recpy_insn` and `btrace_func_from_recpy_func` validate Python record objects against live thread btrace state; `btpy_item_new` distinguishes normal instructions, gaps, and auxiliary entries; `recpy_bt_*` accessors implement most `gdb.Record*` behavior for `RECORD_METHOD_BTRACE`.
- Dependencies: `btrace` iterators/config, thread state, disassembly (`gdb_print_insn`), memory reads, record target control (`target_goto_record*`, `btrace_fetch`, `btrace_clear`), and Python record types declared in `py-record.c`.
- Integration role: this is the concrete backend behind generic `gdb.Record`, `gdb.RecordInstruction`, `gdb.RecordFunctionSegment`, and `gdb.RecordAuxiliary` objects when the active recorder is btrace.
- Risks: objects hold raw `thread_info*` and numeric identities, so later access depends on thread/trace still existing; `recpy_bt_insn_data` creates a `PyBytes` then a memoryview without visibly releasing the intermediate reference; list boundaries use inclusive/exclusive conventions that are subtle (`first`, `last`, `step`, `btpy_list_length`, slice reconstruction); many paths fetch trace lazily, so state can change between object creation and access.
- Study notes: `instruction_history` and `function_call_history` return custom list-like objects, not Python lists; `recpy_call_filter` wires Python `gdb.ptwrite` filtering into `btrace_thread_info`; gap entries are emitted when decode errors exist at an instruction number.
