# Research: sources/gcc/gcc/config/nds32/nds32-relax-opt.cc

## Purpose
This file implements the NDS32 `relax_opt` RTL pass. Its job is not to rewrite code into final shorter instructions itself, but to identify instruction groups that are safe linker-relaxation candidates and insert `relax_group` markers so the linker can later collapse symbol-address materialization and related load/store sequences.

## Important APIs/data structures
- Global state: `static int relax_group_id` and `nds32_alloc_relax_group_id()` provide monotonically increasing group identifiers.
- Pattern classifiers: `nds32_reg_base_load_store_p`, `nds32_sp_base_or_plus_load_store_p`, `nds32_plus_reg_load_store_p`, `nds32_ict_const_p`, `nds32_float_reg_load_store_p`.
- PIC/TLS helpers: `nds32_pic_tls_group`, `nds32_pic_tls_symbol_type`, `nds32_group_tls_insn`.
- Group builders: `nds32_group_insns`, `nds32_group_float_insns`, `nds32_relax_group`.
- Temporary container: `static auto_vec<rtx_insn *, 32> nds32_group_infos` collects secondary instructions discovered while validating PIC/TLS use chains.
- Pass plumbing: `pass_data_nds32_relax_opt`, `pass_nds32_relax_opt`, and `make_pass_nds32_relax_opt`.

## Control flow
- The pass is gated by `TARGET_RELAX_HINT`; `execute()` calls `nds32_relax_opt()`, which in turn runs `nds32_relax_group()` and returns success.
- `nds32_relax_group()` prepares dataflow and dominator information with `df_chain_add_problem`, `df_analyze`, and `calculate_dominance_info`, then walks active RTL instructions.
- For each candidate instruction:
  - `CODE_FOR_sethi` with a symbolic operand and non-ICT constant is passed to `nds32_group_insns`.
  - `CODE_FOR_tls_ie` and `CODE_FOR_tls_desc` are normalized by `nds32_group_tls_insn`.
  - If single-precision FPU support is enabled, `CODE_FOR_move_addr` candidates are passed to `nds32_group_float_insns`.
- `nds32_group_insns()` validates every use of the `sethi` definition:
  - all uses must be active, dominated by the defining insn, and effectively single-use from the low-part perspective
  - each use must be either `lo_sum`, a symbol load/store, or a register-base load/store not rooted on `sp/fp`
  - once validated, the function emits a `gen_relax_group (group_id)` marker before the `sethi` and before each active use
  - if a `lo_sum` carries PIC/TLS-style UNSPEC relocation, `nds32_pic_tls_group()` may rewrite an `addsi3` use into `UNSPEC_ADD32` and collect additional relaxed uses for the same group
- `nds32_group_float_insns()` performs a similar dataflow walk for `la` plus floating load/store sequences, but requires direct register or `[reg + const]` float addressing and rejects post-update forms.
- `nds32_group_tls_insn()` patches existing RTL placeholders whose `UNSPEC_VOLATILE_RELAX_GROUP` operand still needs a concrete group id.
- The pass explicitly calls `df_finish_pass (false)` before freeing dominance info because it destroys CFG-side structures itself rather than relying only on pass-manager TODO cleanup.

## Dependencies
- GCC RTL pass infrastructure: `tree-pass.h`, `cfgrtl.h`, `df.h`, dominance APIs, `emit-rtl.h`, `recog.h`, `insn-attr.h`.
- Target/backend helpers from the NDS32 port, including `nds32_symbol_load_store_p`, `nds32_const_unspec_p`, `find_post_update_rtx`, `nds32_indirect_call_referenced_p`, and operand predicates generated from the machine description.
- Generated instruction codes and constructors such as `CODE_FOR_sethi`, `CODE_FOR_lo_sum`, `CODE_FOR_addsi3`, `CODE_FOR_move_addr`, `CODE_FOR_tls_ie`, `CODE_FOR_tls_desc`, `gen_relax_group`, and relocation UNSPEC tags like `UNSPEC_GOTOFF`, `UNSPEC_TLSLE`, and `UNSPEC_VOLATILE_RELAX_GROUP`.

## Integration points
- The pass is part of the NDS32 RTL optimization pipeline and must be registered through `make_pass_nds32_relax_opt`.
- It communicates with the linker via inserted relax-group directives encoded as RTL instructions.
- It relies on earlier instruction selection having produced canonical `sethi`/`lo_sum`/load-store sequences; if canonicalization changes, relax grouping coverage changes too.
- PIC, TLS, GOT, and float address-loading patterns are all integrated here because they share the “materialize symbol address then consume it nearby” shape.

## Risks
- Grouping is conservative but structurally strict. Any alternate address-materialization sequence, extra use, or non-dominated use causes the entire group to be skipped, reducing relaxation opportunities.
- The pass mutates RTL in `nds32_pic_tls_group()` by replacing `addsi3` source with `UNSPEC_ADD32`. If later passes assume the unmodified form, subtle interactions are possible.
- Dataflow assumptions are local to basic-block dominance and active-insn status. Cross-block but still safe linker-relaxable patterns are intentionally ignored.
- The static `relax_group_id` counter assumes one linear pass execution context; that is normal for GCC passes, but it is mutable global state.
- Bugs here are more likely to cause missed optimization or malformed relax hints than direct semantic miscompilation, but incorrect grouping metadata could still break linker relaxation.

## Test/build signals
- Successful build of the NDS32 backend requires the pass class, pass data, and generated insn constructors to stay in sync.
- Useful runtime signals include assembly/RTL dumps showing inserted `relax_group` markers around `sethi`/`lo_sum`/load-store or float-address sequences when `TARGET_RELAX_HINT` is enabled.
- Regression tests should cover GOT/GOTOFF/TLSLE/TLSIE/TLSDESC paths, float-address loads, exclusion of `sp`/`fp`-based accesses, and cases with multiple uses that must not be grouped.
