# Research: sources/bpftrace/src/ast/passes/codegen_llvm.h

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/codegen_llvm.h`
- Purpose: declares the compile-stage pass API and the state objects passed between stages.
- Important symbols: `CompileContext` owns the shared `llvm::LLVMContext`; `CompiledModule` wraps the generated `llvm::Module`; `BpfObject` wraps emitted ELF bytes; `AllCompilePasses()` fixes the normal order: compile, link bitcode, verify, optimize, emit object, gather extern objects, final link.
- Dependencies/integration: depends on the generic pass manager plus `link.h`; consumers can assemble the whole backend pipeline from these factories.
- Risks/study notes: pass ordering is contractual here. `CreateVerifyPass()` runs before `CreateOptimizePass()`, so optimization is assumed not to introduce invalid IR; `CreateExternObjectPass()`/`CreateLinkPass()` are backend-link steps, not AST steps.
