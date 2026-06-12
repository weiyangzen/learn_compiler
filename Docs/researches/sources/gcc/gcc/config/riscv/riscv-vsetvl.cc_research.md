# Research: sources/gcc/gcc/config/riscv/riscv-vsetvl.cc

## Purpose

This file implements GCC's late RTL `vsetvl` optimization pass for RISC-V vector code. Its job is to ensure that RVV instructions execute with the correct `vl` and `vtype` state while minimizing the number of emitted `vsetvl` instructions. The pass has two modes: a simple insertion mode for `-O0` or forced-simple strategy, and a multi-phase optimization mode that fuses local demands, hoists compatible vector-state requirements across CFG edges, applies PRE/LCM-based redundancy elimination, emits the final RTL changes, and then cleans up redundant AVL/VL operands.

## Important APIs/Data Structures

- `vsetvl_info`
  Captures the vector configuration demand or definition associated with an RTL/SSA instruction. It stores the owning instruction and block, AVL and VL RTL operands, AVL reaching definition, SEW/LMUL/ratio values, tail and mask policy bits, demand classifications, state (`UNINITIALIZED`, `VALID`, `UNKNOWN`, `EMPTY`), deletion/change flags, and fault-only-first `read_vl` linkage. It also parses instructions, synthesizes replacement `vsetvl` patterns, compares demand records, and dumps diagnostics.
- `vsetvl_block_info`
  Represents the pass's virtual CFG node per basic block. It tracks profile probability, a `local_infos` vector of per-insn virtual `vsetvl` states, an optional `global_info` used for hoisted edge/header state, and accessors for entry/exit virtual state.
- `demand_system`
  Encapsulates compatibility, availability, and merge logic for three demand dimensions:
  - SEW/LMUL demand via `sew_lmul_demand_type`
  - tail/mask policy demand via `policy_demand_type`
  - AVL demand via `avl_demand_type`
  It uses rule tables from `riscv-vsetvl.def` and helper predicates such as `avl_equal_p`, `can_use_next_avl_p`, `sew_lmul_compatible_p`, and `merge_*`.
- `pre_vsetvl`
  Owns the optimization workflow and all dataflow state. Key members include:
  - `m_vector_block_infos` for the virtual CFG
  - `m_reg_def_loc` and `m_reg_use_loc` for per-block GPR defs/uses relevant to VL/AVL motion
  - `m_vsetvl_def_in/out` and `m_vsetvl_avl_reach_in/out` for reaching-definition analysis
  - `m_exprs`, `m_avloc`, `m_antloc`, `m_transp`, `m_insert`, `m_del`, and `m_edges` for PRE/LCM
  - `m_delete_list` for stale real `vsetvl` instructions found during fusion
- `pass_vsetvl`
  GCC RTL pass wrapper with `gate` on `TARGET_VECTOR`, `execute`, `simple_vsetvl`, and `lazy_vsetvl`.
- Supporting helper APIs
  The file relies on GCC RTL/SSA and CFG infrastructure such as `init_rtl_ssa`, `split_all_insns`, `has_vector_insn`, `compute_available`, `compute_antinout_edge`, `compute_earliest`, `pre_edge_lcm_avs`, `insert_insn_on_edge`, `commit_edge_insertions`, `df_analyze`, and target hooks/helpers like `vsetvl_insn_p`, `vector_config_insn_p`, `get_avl`, `get_vl`, `get_sew`, `get_vlmul`, `fault_first_load_p`, and `emit_fof_read_vls`.

## Control Flow

`pass_vsetvl::execute` is the main entry point. It returns early for empty CFGs, force-splits RTL before analysis because pre-split vector instructions are unstable, skips functions with no vector instructions, and then chooses either:

- `simple_vsetvl()`
  Scans all basic blocks and inserts a `vsetvl` before every instruction with a `vtype` operand. This path is used when optimization is disabled or the strategy is `VSETVL_SIMPLE`. It ends by emitting missing `read_vl` instructions for fault-only-first loads.
- `lazy_vsetvl()`
  Runs the full optimizer:
  1. `fuse_local_vsetvl_info()`
     Builds `vsetvl_info` records for real nondebug instructions per SSA block, records GPR defs and relevant non-`vsetvl` uses, and performs within-block fusion. Compatible or already-available demands are merged; redundant real `vsetvl` instructions are queued for deletion unless their VL result still feeds AVL uses.
  2. `earliest_fuse_vsetvl_info()`
     Recomputes reaching definitions and LCM local properties, then uses `compute_earliest` on expressions extracted from block entry/exit virtual states. It tries to hoist vector state to predecessor blocks when transparency, compatibility, live-range safety, and probability heuristics allow it. Conflicts can cause a hoisted block or its dominator to be reset to empty.
  3. `pre_global_vsetvl_info()`
     Runs PRE/LCM using `pre_edge_lcm_avs`, marks deletions at block headers, removes entries that are fully available from all predecessors, and marks some states as `change_vtype_only` when AVL/ratio already agree and only `vtype` needs rewriting.
  4. `emit_vsetvl()`
     Removes fake exit edges, then mutates real RTL:
     - deletes marked real `vsetvl` instructions
     - rewrites existing `vsetvl` instructions when the virtual state changed
     - inserts missing `vsetvl` before RVV users
     - inserts edge `vsetvl` instructions for hoisted footer states and LCM insertions
     - commits edge insertions if needed
  5. Phase 4b emits missing `read_vl` instructions for fault-only-first loads.
  6. `cleanup()`
     Removes AVL operands that merely mirror VL, drops unused `vsetvl` destination registers by switching to discard-result forms, and deletes placeholder `vsetvl_pre` instructions.
  7. `finish()`
     Tears down RTL SSA state and frees all bitmap/edge-list allocations.

The main dataflow helpers are:

- `compute_reaching_definition()`
  A forward worklist solver similar to LCM availability computation, but with special handling for ENTRY predecessors.
- `compute_vsetvl_def_data()`
  Builds reaching-definition bitmaps both for virtual `vsetvl` expressions and for AVL sources carried in VL destination registers.
- `compute_lcm_local_properties()`
  Constructs the expression universe, local availability/anticipatability, transparency, and kill sets used by both hoisting and PRE.

## Dependencies

- GCC RTL and pass framework headers:
  `rtl.h`, `tree-pass.h`, `insn-config.h`, `insn-attr.h`, `insn-opinit.h`, `cfgrtl.h`, `cfganal.h`, `cfgcleanup.h`, `cfgloop.h`, `gcse.h`, `lcm.h`, `predict.h`, `profile-count.h`
- GCC dataflow / SSA:
  `df.h`, `rtl-ssa.h`
- RISC-V backend helpers and target state:
  `target.h`, `tm.h`, `tm-constrs.h`, `backend.h`, and the `riscv_vector` namespace
- Rule table include:
  `riscv-vsetvl.def`

The file is tightly coupled to target-specific predicates and generators such as `gen_vsetvl`, `gen_vsetvl_discard_result`, `gen_vsetvl_vtype_change_only`, `TARGET_VECTOR`, `TARGET_XTHEADVECTOR`, and `vsetvl_strategy`.

## Integration Points

- Registered through `make_pass_vsetvl`, producing an `rtl_opt_pass` named `"vsetvl"`.
- Consumes and mutates late RTL after `split_all_insns`, using RTL SSA for precise def/use reasoning.
- Cooperates with target-specific vector instruction descriptions through instruction attributes (`ratio`, `merge_op_idx`, type classification, VL/VTYPE operands).
- Uses profile probabilities and dominator information to guide cross-block hoisting decisions.
- Emits edge instructions via GCC's edge insertion machinery, so later CFG cleanup and branch shortening must see valid, committed edge RTL.
- Explicitly handles fault-only-first loads by connecting `vsetvl` analysis to `read_vl` emission logic.

## Risks

- Correctness depends on conservative motion checks for VL and AVL. The file explicitly treats calls, asm, and unknown VL/VTYPE writers as `UNKNOWN`, because moving across them is unsafe.
- Hoisting is intentionally restricted by transparency, live-range checks, and probability heuristics. The comments note known missed-optimization cases where a register is only reused by other `vsetvl`s, and an XFAILed testcase is mentioned in the source.
- Compile-time cost is a first-order concern. `compute_transparent` and `compute_lcm_local_properties` are called out as sensitive on large CFGs such as SPEC `wrf`.
- The pass must avoid deleting a real `vsetvl` whose VL result still acts as an AVL input to another `vsetvl`; this is why `reg_single_use_in_avl` and `m_delete_list` filtering exist.
- Infinite loops and malformed dataflow can produce partial or conservative behavior; the code has guards around fake exit edges, edge bitmaps with multiple set bits, and comments referencing wrong dataflow for some infinite-loop cases.
- `change_vtype_only` is disabled for `TARGET_XTHEADVECTOR`, so backend-specific architectural differences affect the transformation space.

## Test/Build Signals

- The file contains extensive `dump_file` and `TDF_DETAILS` diagnostics for each phase, including expression lists, bitmap sets, fusion decisions, insertions, deletions, and RTL before/after rewrites. These dumps are the primary debugging and regression-analysis signal.
- The source comments reference concrete regression context:
  - PR113696 for dominator reset behavior during ineffective hoists
  - `rvv/vsetvl/avl_single-68.c` as a known transparency-related missed optimization
  - `pr61634.c` as an example where infinite-loop dataflow can become unreliable
- Build-wise, this pass depends on the RISC-V vector backend being enabled (`TARGET_VECTOR`) and on the generated instruction patterns/attributes matching the predicates used here. Breakage would likely surface as GCC backend compile failures or RTL verification failures in `validate_change_or_fail`.
