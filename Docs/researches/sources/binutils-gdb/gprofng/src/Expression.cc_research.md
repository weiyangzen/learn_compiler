# Research: sources/binutils-gdb/gprofng/src/Expression.cc

Source group: `group-000468-36e6591ee5a6`
Grouped report: `Docs/researches/groups/group-000468-36e6591ee5a6_research.md`

## `sources/binutils-gdb/gprofng/src/Expression.cc`
- Purpose: evaluator and partial evaluator for the filter/expression language used over experiments and event rows. It can resolve raw properties, synthetic properties, stack-derived identities, sample/GC mappings, Java thread mappings, and name-based selectors.
- Important symbols/config: `Expression::Context` carries `DbeView`, `Experiment`, `DataView`, and event index. `getVal()` is the semantic core for `PROP_*` lookup and synthetic expansions; `bEval()` executes the AST; `pEval()` folds function/file/java-name queries into concrete ID lists and swaps in `OP_LIBRARY_*` variants when hide/library mode is active.
- Dependencies/integration: depends on `DbeSession` lookup/match APIs, `DbeView` view mode and compare mode, `CallStack` stack nodes, `Histable` conversions, and experiment helpers like `map_event_to_Sample`, `map_event_to_GCEvent`, and `map_pckt_to_Jthread`. It is the filter engine that turns UI/query predicates into row-level tests.
- Risks: evaluation is stateful because `Value.next` chains are built through AST nodes during `getVal()`. `passes()` defaults to `true` if evaluation fails, which is permissive and could hide filter-resolution errors. Deep recursion and repeated object lookup can be expensive on long stack/list expressions.
- Study notes: pay attention to timestamp semantics: `PROP_ATSTAMP` stays absolute, `PROP_ETSTAMP` is relative to the experiment, and `PROP_TSTAMP` is rebased to the founder experiment. Stack properties (`PROP_STACK*`, `PROP_MSTACK*`, `PROP_USTACK*`, `PROP_XSTACK*`) expand into linked value sequences, not scalars.
