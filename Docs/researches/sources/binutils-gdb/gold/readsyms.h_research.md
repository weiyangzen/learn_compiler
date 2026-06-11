# Research: sources/binutils-gdb/gold/readsyms.h

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/readsyms.h`

Purpose: declares the task types and helper container used by symbol-reading and input classification.

Important symbols/configuration:
- `Read_symbols`: reads/classifies an input, queues downstream work, and carries `this_blocker_`/`next_blocker_` sequencing tokens.
- `Add_symbols`: ordered mutation task for symbol table/object registration.
- `Read_member`, `Check_script`, `Check_library`: incremental-link fast-path tasks.
- `Input_group`: owns a `std::vector<Archive*>` for `--start-group` rescanning.
- `Start_group`, `Finish_group`: group fixpoint controller tasks.
- `Read_script`: serialized linker-script reader.
- Shared state threaded through tasks includes `Input_objects*`, `Symbol_table*`, `Layout*`, `Mapfile*`, `Dirsearch*`, `Input_argument*`, `Archive_member*`.

Dependencies:
- `workqueue.h` for `Task`/`Task_token`.
- `object.h` and `incremental.h` for object/archive/incremental types.

Integration role:
- Defines the concurrency contract for symbol ingestion: which task reads, which task mutates, and how ordering barriers propagate between adjacent inputs.

Risks:
- Heavy use of raw pointers and ad hoc ownership rules; destruction responsibility is distributed across `.cc` destructors and downstream tasks.
- The interface exposes many constructor parameters, making call sites error-prone when task roles evolve.

Study notes:
- Read this header with `readsyms.cc`; the header shows task graph shape, the `.cc` shows scheduling semantics.
- `Input_group` ownership is intentionally transferred to plugins in one path, otherwise deleted by `Finish_group`.
