# Research: sources/bpftrace/src/ast/pass_manager.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/pass_manager.cpp`
- Purpose: implements pass-context teardown, pass registration checks, and simple pass iteration.
- Important symbols/config: `PassContext::~PassContext()` destroys stored states in reverse insertion order; `ok()` short-circuits future passes if an `ASTContext` exists with failing diagnostics; `PassManager::add()` validates declared input/output graph soundness before execution.
- Dependencies: `ASTContext` for diagnostic state, `LOG(BUG)` for invariant failures, `Result<>`.
- Integration role: enforces a linear pass pipeline with explicit typed inputs/outputs and early-stop-on-diagnostics behavior.
- Risks: `type_names_` and type IDs are global static registries; no locking is shown around `type_names_`. Registration bugs are fatal. Reverse destruction implies passes may rely on state destructor ordering.
- Study notes: this file is small but important for lifecycle assumptions; combine it with the header templates to understand how lambdas become typed passes.
