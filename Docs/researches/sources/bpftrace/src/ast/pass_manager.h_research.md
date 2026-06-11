# Research: sources/bpftrace/src/ast/pass_manager.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/pass_manager.h`
- Purpose: defines the typed pass framework: `PassContext`, `State<>`, `Pass`, and `PassManager`.
- Important symbols/config: `PassContext::TypeId<T>` assigns stable integer IDs per state type; `State<"name">` gives compile-time named state classes; `Pass::create()` infers pass inputs/outputs from lambda signatures and wraps void/non-`Result` returns; `PassManager::run()` stops executing passes once `ctx.ok()` becomes false.
- Dependencies: `util::TypeName`, `util::Result`, standard functional/type-traits machinery.
- Integration role: this is the composition mechanism for the AST pipeline. It lets passes consume typed prior state, emit one typed output, or mutate shared external state references.
- Risks: `PassContext::get()` returns references from type-erased storage and BUGs on absence; `put(T&)` stores external references with out-of-band lifetime; output uniqueness is global across the pipeline, so duplicate state producers are rejected.
- Study notes: the lambda signature is the API: input parameter references define dependencies, return type defines produced state. This header is the main place to understand pass wiring.
