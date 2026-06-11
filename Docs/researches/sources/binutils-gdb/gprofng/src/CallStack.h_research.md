# Research: sources/binutils-gdb/gprofng/src/CallStack.h

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/CallStack.h`
- Purpose: declares call-stack node/container types and the abstract `CallStack` interface.
- Important symbols/config:
  - `Descendants`: sorted child list with `find/append/insert`.
  - `CallStackNode`: stack DAG node holding `instr`, `ancestor`, and optional `alt_node` for hidden-stack views.
  - `CallStack` static helpers: `stackSize`, `getStackPC`, `getStackPCs`, `setHideStack`, `compare`.
- Dependencies/integration:
  - Includes `Experiment.h`, `DbeLock.h`, and `dbe_structs.h`; forward-declares major analysis objects.
- Integration role: public abstraction used by experiment/view code to store and inspect canonical call stacks without exposing the concrete implementation.
- Risks:
  - Uses raw `void*` for opaque stack handles, so type safety depends entirely on disciplined internal use.
- Study notes: `compare()` orders stacks by `instr->id`, not address, to keep ordering stable across platforms.
