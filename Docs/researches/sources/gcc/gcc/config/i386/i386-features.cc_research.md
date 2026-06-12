# Research: sources/gcc/gcc/config/i386/i386-features.cc

## Purpose
This file is a multi-subsystem implementation unit for the i386 backend. It defines out-of-line xlogue layout logic for `call_ms2sysv` save/restore stubs, a substantial scalar-to-vector RTL optimization pass, vzeroupper and partial-AVX-dependency cleanup passes, x86-specific redundant vector/TLS CSE, APX no-flags conversion, tight-loop alignment, and x86 function multiversioning/ifunc resolver generation (`xlogue_layout` definitions at lines 97-274, STV entry points at 2760-3085, AVX/CSE/APX/loop passes at 3303-5629, and multiversioning logic at 5631-6154).

## Important APIs/Data Structures
- `xlogue_layout` statics define stub base names, register save order, cached stub names, and four pre-instantiated stack-layout variants. `get_instance`, `count_stub_managed_regs`, `is_stub_managed_reg`, and `get_stub_rtx` turn current function state into a concrete outlined-stub choice.
- `scalar_chain`, `general_scalar_chain`, and `timode_scalar_chain` implement the STV optimization’s internal model. They use DF chains, instruction bitmaps, register-conversion maps, and cost accounting to transform scalar integer chains into vector-mode RTL while preserving out-of-chain uses, debug info, and EH-sensitive insertion points.
- `convert_scalars_to_vector` is the pass driver. It builds candidate sets for `SImode`, `DImode`, and optionally `TImode`, filters non-convertible patterns, constructs chains, computes profitability, rewrites RTL, and updates stack alignment and CFG/EH edges when conversions introduce vector spills or inserted side instructions.
- `rest_of_handle_insert_vzeroupper` reuses mode-switching machinery to insert `vzeroupper`, then explicitly strips stale `REG_DEAD`/`REG_UNUSED` notes and re-runs DF analysis.
- `x86_cse_kind` and `redundant_pattern` back the x86-specific CSE pass that consolidates repeated vector broadcasts and repeated TLS materialization patterns by hoisting a single producer to a dominator and replacing duplicates.
- `ix86_apx_nf_convert` scans basic blocks for ranges between a flag-producing compare/store and the next explicit flag set, then strips `FLAGS` clobbers from patterns that have APX NF-capable alternatives.
- `ix86_compare_version_priority`, `dispatch_function_versions`, `ix86_mangle_decl_assembler_name`, `ix86_get_function_versions_dispatcher`, and `ix86_generate_version_dispatcher_body` implement x86 target policy for function multiversioning and IFUNC resolver generation.

## Control Flow
- Xlogue path:
  `xlogue_layout::get_instance` selects one of four layout instances from `cfun->machine` and frame/realignment state; callers then query stack usage or fetch a symbol ref for the correct stub entry.
- STV path:
  `convert_scalars_to_vector` initializes dominance and DF analysis, scans all RTL instructions for mode-specific candidates, optionally removes non-convertible `TImode` regions, repeatedly builds chains, runs `compute_convert_gain`, and if profitable rewrites the chain through `convert`.
- STV rewriting path:
  chain building walks DU/UD links, records definitions needing both scalar and vector forms, inserts conversion copies where chain boundaries exist, mutates instructions into vector forms, rescans them, and finally repairs stack alignment and EH CFG when control-flow-sensitive insertions occurred.
- AVX cleanup path:
  `remove_partial_avx_dependency` rewrites partial XMM-update producers into vector zero-merge sequences, records affected blocks, then hoists a single zero vector producer into a common dominator.
- x86 CSE path:
  the pass classifies candidate broadcasts/TLS patterns, groups equal patterns by source and mode, replaces duplicates with register uses, then emits a single dominating vector set or TLS call to feed all replacements.
- Multiversioning path:
  dispatcher creation finds the default version chain, creates an ifunc dispatcher/resolver when the target supports it, sorts versions by ISA priority, emits `__builtin_cpu_init`, adds predicate-driven conditional returns to each version, and rebuilds cgraph edges.

## Dependencies
- This file depends on a large fraction of the GCC backend and middle-end infrastructure: RTL mutation, DF dataflow, CFG and loop APIs, cgraph, target hooks, machine attributes, pass manager, diagnostics, dwarf/debug support, and tree/gimple builders.
- It includes both `i386-features.h` and `i386-expand.h`; the latter is used directly for `ix86_convert_const_wide_int_to_broadcast`.
- Many transformations depend on target feature macros and cost tables such as `TARGET_AVX`, `TARGET_SSE2`, `TARGET_STV`, `TARGET_APX_NF`, `TARGET_ALIGN_TIGHT_LOOPS`, and `ix86_cost`.
- Multiversioning depends on cgraph function-version metadata, ifunc availability, assembler-name mutation, and x86 builtin predicate generation.

## Integration Points
- Pass factories such as `make_pass_stv`, `make_pass_insert_vzeroupper`, `make_pass_remove_partial_avx_dependency`, `make_pass_x86_cse`, `make_pass_apx_nf_convert`, and `make_pass_align_tight_loops` plug directly into the RTL pass pipeline.
- `xlogue_layout` integrates with prologue/epilogue generation and ABI transition helpers elsewhere in the i386 backend.
- The CSE and AVX cleanup logic integrate with post-reload/post-lowering RTL cleanup, where target-specific instruction forms are visible and safe to rewrite.
- Multiversioning routines integrate with front-end `target`/`target_clones` attributes, cgraph version chains, symbol mangling, and ELF ifunc emission.
- The file also bridges to EH handling by splitting blocks and recreating EH edges after inserted instructions with `REG_EH_REGION` implications.

## Risks
- The file mutates RTL aggressively. Many paths depend on `recog_memoized`, `df_insn_rescan`, and manual note maintenance; if any rewritten pattern is invalid, the failure may appear late as an RTL recognizer or reload problem.
- Several transforms are cost-model-driven. Wrong profitability estimates can regress performance or code size silently.
- The STV pass modifies stack-alignment requirements after conversion. Missing one related piece of state could produce bad spills, argument RTL mismatches, or tail-call issues.
- EH-sensitive insertion is fragile. The code explicitly tracks control-flow-sensitive insertions and repairs CFG/EH edges afterward; missing a case would mis-model exceptions.
- The multiversioning path assumes ifunc support and imposes x86-specific priority ordering that is acknowledged in comments as imperfect when multiple versions are compatible.
- APX NF conversion removes `FLAGS` clobbers from parallel RTL based on sequencing assumptions; if the analysis misses a real flag dependency, the result is semantically wrong machine code.

## Test/Build Signals
- The file is full of internal validation points: `gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`, `fatal_insn_not_found`, and repeated recognizer rescans are strong signals that malformed RTL should fail during compiler execution rather than silently persist.
- It includes selftest headers, although the excerpted code does not define local selftests; practical coverage is more likely through target regression suites covering vectorization, TLS models, AVX transitions, APX codegen, CET/ENDBR flows, loop alignment, and function multiversioning.
- Pass gating is explicit (`TARGET_STV`, `TARGET_AVX`, `TARGET_APX_NF`, `optimize > 1`, speed-only gates), which means many behaviors only appear in optimized target-specific test runs.
- Build integration signals are the pass-constructor exports and the heavy use of generated machine attributes and patterns; if the machine description or mode definitions drift, this file will typically fail during compile or recognizer validation.
