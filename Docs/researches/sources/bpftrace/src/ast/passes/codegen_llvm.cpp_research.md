# Research: sources/bpftrace/src/ast/passes/codegen_llvm.cpp

Source group: `group-004689-a486bbd62612`
Grouped report: `Docs/researches/groups/group-004689-a486bbd62612_research.md`

## `sources/bpftrace/src/ast/passes/codegen_llvm.cpp`
- Purpose: the main AST-to-LLVM/BPF lowering pass. `CodegenLLVM` is a `Visitor<..., ScopedExpr>` that emits LLVM IR for expressions, statements, probes, subprograms, maps, globals, helper calls, and final object-generation pipeline steps.
- Important symbols: `ScopedExpr` is the core lifetime wrapper for SSA values plus deferred cleanup; `getTargetMachine()` builds a singleton BPF target machine; `generate_maps()`/`generate_global_vars()` emit libbpf-style globals; `createLog2Function()`/`createLinearFunction()` synthesize inlined histogram helpers; `createFormatStringCall()`, `createPrintMapCall()`, `createJoinCall()` package async/ringbuf payloads.
- Dependencies/integration: tightly coupled to `IRBuilderBPF`, `DIBuilderBPF`, `TypeMap`, `RequiredResources`, `BPFtrace` runtime resources/config, LLVM IR/pass APIs, and libbpf expectations for `.maps`, license, and object layout. `compile()` is the pass entrypoint; bottom-of-file pass factories wire init, compile, bitcode linking, verification, optimization, object emission, IR dump, and asm dump.
- Risks/study notes: this file carries a lot of semantic policy, not just codegen. Lifetime correctness is manual and subtle; `AssignVarStatement` explicitly `disarm()`s array/ctype temporaries, leaking frame storage by design and calling it a bug. Control-flow emission for probes/loops/ifs is highly stateful (`ctx_`, `scope_`, `current_attach_point_`, `loops_`, `inside_subprog_`), so read it alongside earlier AST-normalization passes. LLVM-version `#if` gates and many helper abstractions mean behavior depends on both bpftrace typing and builder implementations not shown here.
