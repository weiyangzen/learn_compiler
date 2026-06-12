# Research: sources/gcc/gcc/config/i386/i386-features.h

## Purpose
This header declares the public interface and core data structures for several x86 backend feature subsystems: out-of-line save/restore stubs for `ms_abi` to `sysv_abi` transitions, scalar-to-vector RTL conversion chains, and function multiversioning support (`xlogue_layout`, `scalar_chain`, derived chain classes, and exported helpers at lines 22-214).

## Important APIs/Data Structures
- `enum xlogue_stub` and `enum xlogue_stub_sets` name the save/restore stub families and the stack-alignment/frame-pointer layout variants.
- `class xlogue_layout` is the central ABI-layout model for out-of-line stubs. It stores per-register offset metadata in `reginfo`, exposes helpers to derive stack usage and stub base-pointer offsets, and caches lazily generated stub symbol names.
- `xlogue_layout` constants such as `STUB_INDEX_OFFSET`, `MIN_REGS`, `MAX_REGS`, and `MAX_EXTRA_REGS` encode the contract between the stub generator and callers that decide how many registers can be delegated to the stub.
- `class scalar_chain` models a connected RTL subgraph that may be profitably converted from scalar integer operations to vector operations. Its state includes instruction/definition bitmaps, dual-mode conversion bookkeeping, a `defs_map`, weighted costs, and a list of control-flow-sensitive instructions.
- `general_scalar_chain` handles `SImode`/`DImode` chains; `timode_scalar_chain` specializes the conversion policy and debug fixups for `TImode` to `V1TImode`.
- Exported functions such as `ix86_save_reg`, `ix86_compare_version_priority`, `ix86_generate_version_dispatcher_body`, `ix86_get_function_versions_dispatcher`, and `ix86_mangle_decl_assembler_name` connect this header to prologue generation and multiversioning.

## Control Flow
- `xlogue_layout` is used by prologue/epilogue code to choose a layout variant from current function state, compute the set of registers a stub can manage, and then materialize or reference the matching helper symbol.
- `scalar_chain` instances are built by RTL optimization passes. A pass identifies candidate instructions, builds a chain over def-use edges, computes profitability, inserts conversion copies where required, then rewrites instructions through a derived `convert_insn` implementation.
- Multiversioning entry points exported here are called by GCC’s cgraph and target hook machinery when versioned functions or target clones need priorities, mangled names, dispatchers, or resolver bodies.

## Dependencies
- This header depends deeply on GCC backend types and utilities: `rtx`, `rtx_insn`, `bitmap`, `df_ref`, `hash_map`, `auto_vec`, `sreal`, `basic_block`, `tree`, and `machine_mode`.
- `xlogue_layout` depends on current-function globals like `cfun` and machine-function state even though the implementation lives in `i386-features.cc`.
- The scalar-chain classes assume dataflow analysis (`df`) and RTL mutation infrastructure exist in the including translation unit.

## Integration Points
- Implemented primarily by `i386-features.cc`, which defines `xlogue_layout`, the STV pass, and the multiversioning helpers declared here.
- Used from the i386 backend’s prologue/epilogue, RTL pass construction, and target hook plumbing.
- Interacts with mode definitions from `i386-modes.def`, since the scalar/vector conversions reference modes like `V2DImode`, `V4SImode`, and `V1TImode`.
- Ties function multiversioning into cgraph/ifunc logic by exporting dispatcher and assembler-name helpers for the generic middle end.

## Risks
- `xlogue_layout` embeds ABI-sensitive constants and register ordering. Any inconsistency with the actual out-of-line stub implementation would corrupt save/restore behavior.
- `scalar_chain` is stateful and mutation-heavy. Incorrect bitmap bookkeeping or def/use rewriting can create invalid RTL, stale debug info, or broken EH/control-flow edges.
- The header exposes classes with many implementation assumptions but minimal encapsulation. Backend refactors can easily break invariants across translation units.
- Multiversioning helpers are target-policy code. Priority ordering or mangling changes can silently alter runtime dispatch behavior and symbol ABI.

## Test/Build Signals
- Compile-time signals include template/type correctness across bitmap, DF, and RTL headers; this header will fail quickly if those interfaces drift.
- Runtime/backend validation relies on implementation-side `gcc_assert` checks and recognizer rescans in `i386-features.cc`.
- Regression coverage is likely indirect through target tests for `target`/`target_clones`, ABI thunking, and scalar-to-vector optimization behavior rather than header-only tests.
