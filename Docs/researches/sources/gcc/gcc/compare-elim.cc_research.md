# Research: sources/gcc/gcc/compare-elim.cc

**Purpose**  
Implements the post-reload compare-elimination RTL pass for targets whose arithmetic or move instructions clobber flags and therefore cannot rely on earlier compare-combine opportunities.

**Important APIs/Data Structures**  
`comparison` records one compare insn, the last preceding flags clobber, tracked operands, EH region, recorded uses, and liveness facts. `comparison_use` records one recognized consumer of the flags register. Core helpers include `conforming_compare`, `arithmetic_flags_clobber_p`, `find_flags_uses_in_insn`, `can_eliminate_compare`, `equivalent_reg_at_start`, `can_merge_compare_into_arith`, `try_validate_parallel`, `try_merge_compare`, and `try_eliminate_compare`. The pass class is `pass_compare_elim_after_reload`.

**Control Flow**  
`execute_compare_elim_after_reload` runs DF analysis, discovers candidate compares with a dominator walk, deletes duplicate compares in-place during discovery, then iterates all remaining `comparison` records trying to fold each compare into an earlier arithmetic setter or prior flags-clobbering insn. Successful elimination rewrites RTL into a two-set `PARALLEL`, updates CC modes when needed, applies grouped changes, and deletes the standalone compare.

**Dependencies**  
Depends on RTL dataflow (`df.h`), target hooks such as `targetm.flags_regnum` and `targetm.cc_modes_compatible`, recognizer/validation support, CFG and dominance utilities, and optional `SELECT_CC_MODE` target logic.

**Integration Points**  
This pass runs after reload and after compare-using patterns have been split. Targets opt in by setting `flag_compare_elim_after_reload` and providing a valid flags register plus compatible instruction patterns where arithmetic and compare can coexist in a `PARALLEL`.

**Risks**  
The pass is correctness-sensitive. It assumes strict RTL pattern shapes, recognized flag uses, and absence of side effects in merged expressions. Missed unusual uses mark a comparison as unsafe, but a wrong acceptance path could silently miscompile condition-code consumers, especially across EH regions or CC-mode changes.

**Test/Build Signals**  
Useful signals are RTL tests covering duplicate compare removal, compare merging into arithmetic, EH-note preservation, targets with and without `SELECT_CC_MODE`, and verification passes enabled by `TODO_df_verify`. Successful validation of generated `PARALLEL` patterns is a key build/runtime signal.
