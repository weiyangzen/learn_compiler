# Research: sources/bpftrace/src/ast/irbuilderbpf.h

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/irbuilderbpf.h`
- Purpose: declares the BPF-specific IR builder surface used by AST/codegen passes.
- Important symbols/config: public API covers type lowering, map access, helper calls, probe reads, output, builtin/context extraction, runtime errors, safe pointer arithmetic, min/max, checked binops, and allocation helpers. `CREATE_ATOMIC_RMW` normalizes LLVM atomic-RMW construction. `preserve_static_offset_` caches the LLVM intrinsic declaration for verifier-safe GEPs.
- Dependencies: inherits from `llvm::IRBuilder<>`; depends on AST types (`Binop`, `Location`), `AsyncIds`, `BPFtrace`, and `SizedType`/`StackType`.
- Integration role: the header is effectively the contract between semantic/codegen passes and low-level BPF IR emission. Comments explain important invariants, especially lifetime handling and pointer-size rules.
- Risks: declarations expose a large, stateful API; misuse can easily produce unverifiable IR. One private overload `createPerCpuMapLookup(..., PointerType *val_ptr_ty, ...)` is declared here but not shown in the provided cpp, so its behavior lives elsewhere.
- Study notes: the comments around `CreateLifetimeEnd`, `CreateProbeRead`, `CreateSafeGEP`, `getPointerStorageTy`, and `HasTerminator` are high-signal because they encode the verifier/LLVM constraints the implementation is built around.
