# Research: sources/gcc/gcc/lower-subreg.cc

## Purpose
This file implements the RTL “lower subreg” passes that decompose profitable multiword pseudo-register operations into word-sized pieces. The goal is to replace wide pseudo copies, zero-extends, and certain shifts with narrower operations when target cost modeling says that split forms are better for size or speed.

## Important APIs/Data Structures
- Target-specific policy state from `lower-subreg.h`:
  - `target_lower_subreg`
  - `lower_subreg_choices`
  - `default_target_lower_subreg`
  - `this_target_lower_subreg`
- Local global state used during one pass execution:
  - `decomposable_context`
  - `non_decomposable_context`
  - `subreg_context`
  - `reg_copy_graph`
- Cost-model helpers:
  - `struct cost_rtxes`
  - `interesting_mode_p`
  - `shift_cost`
  - `compute_splitting_shift`
  - `compute_costs`
  - `init_lower_subreg`
- Discovery/classification helpers:
  - `simple_move_operand`
  - `operand_for_swap_move_operator`
  - `simple_move`
  - `find_pseudo_copy`
  - `propagate_pseudo_copies`
  - `enum classify_move_insn`
  - `find_decomposable_subregs`
- Rewrite pipeline helpers:
  - `decompose_register`
  - `resolve_simple_move`
  - `find_decomposable_shift_zext`
  - `resolve_shift_zext`
  - `resolve_subreg_use`
  - `resolve_reg_notes`
  - `resolve_clobber`
  - `resolve_use`
  - `resolve_debug`
- Pass entrypoints:
  - `make_pass_lower_subreg`
  - `make_pass_lower_subreg2`
  - `make_pass_lower_subreg3`
  - `decompose_multiword_subregs`

## Control Flow
1. `init_lower_subreg()` runs per target and computes two profitability profiles, one for size and one for speed. It fills `choices[0]` and `choices[1]` with:
   - which multiword move modes should be split
   - whether wide zero-extends should be split
   - which wide shifts by `BITS_PER_WORD + k` should be split
2. The actual passes are exposed as three RTL pass objects:
   - `subreg1`: gated by `flag_split_wide_types`, calls `decompose_multiword_subregs(false)`
   - `subreg2`: gated by `flag_split_wide_types && flag_split_wide_types_early`, calls `decompose_multiword_subregs(true)`
   - `subreg3`: gated by `flag_split_wide_types`, calls `decompose_multiword_subregs(true)`
3. `decompose_multiword_subregs(decompose_copies)` first dumps decisions, then exits early if the target has no profitable modes or the current function has no relevant wide pseudos.
4. If DF is present, it enables deferred rescans and runs `run_word_dce()` before scanning.
5. It allocates context bitmaps and the pseudo-copy graph, then scans every insn in every basic block:
   - handles split-worthy shifts/zero-extends early
   - recognizes simple wide moves through `simple_move`
   - records pseudo-to-pseudo copies for later propagation
   - walks operands with `find_decomposable_subregs` to mark registers seen in decomposable and non-decomposable contexts
6. After scanning, it subtracts forbidden contexts, propagates decomposability across pseudo copies, and calls `decompose_register(regno)` for every surviving candidate.
7. It then makes a second full insn pass to rewrite actual RTL:
   - simple moves are expanded with `resolve_simple_move`
   - split shifts/zero-extends are replaced with `resolve_shift_zext`
   - operand references are rewritten through `resolve_subreg_use`
   - notes, clobbers, uses, and debug insns are repaired
   - validated operand and dup replacements are committed as a change group
8. If splitting a potentially trapping load created mid-block control-flow insns, the pass later splits those basic blocks and synthesizes EH edges.
9. Finally it frees the copy graph and all temporary bitmaps.

## Dependencies
- RTL and CFG infrastructure:
  - `rtl.h`
  - `emit-rtl.h`
  - `recog.h`
  - `cfgrtl.h`
  - `cfgbuild.h`
  - `tree-pass.h`
- DF and clean-up support:
  - `df.h`
  - `run_word_dce`
  - deferred rescan support
- Target hooks and machine descriptions:
  - `target.h`
  - `tm_p.h`
  - `insn-config.h`
  - cost APIs such as `set_rtx_cost` and `set_src_cost`
- RTL expansion/simplification helpers:
  - `simplify_gen_subreg`
  - `simplify_gen_unary`
  - `emit_move_insn`
  - `force_operand`
- Exception/CFG repair helpers for rewritten trapping loads:
  - `split_block`
  - `rtl_make_eh_edge`

## Integration Points
- `lower-subreg.h` provides the per-target choice structures shared between initialization and pass execution.
- The three pass constructors integrate this logic into the RTL pass pipeline at different scheduling points, with the later two willing to decompose copies as well as explicit subreg users.
- The pass affects later CSE, register allocation, and machine-dependent combine/reload behavior by turning wide pseudos into sets of word-sized pseudos.
- Target maintainers can tune the transformation indirectly by changing machine cost models; the comments explicitly position `LOG_COSTS` as a tuning aid.

## Risks
- This pass is highly target-sensitive. Wrong cost modeling in `compute_costs` can cause pessimizing decomposition or missed opportunities.
- Profitability and legality are tracked through several bitmaps and a propagated pseudo-copy graph. A missed context classification could decompose a register that still has an unsafe unsplit use.
- Rewriting simple moves may introduce extra trapping loads and mid-block control flow, which is why the pass contains custom block-splitting and EH-edge repair logic. That area is structurally fragile.
- The implementation intentionally limits itself to wide moves plus a narrow set of twice-word shifts and zero-extends. Any broadening of supported forms must preserve mode, note, debug, and exception behavior.
- There are debug-only and note-repair paths (`resolve_debug`, `resolve_reg_notes`) that indicate subtle non-semantic metadata dependencies.

## Test/Build Signals
- The file contains optional `LOG_COSTS` tracing and dump support, showing it is expected to be validated through target-specific inspection as well as functional tests.
- The multiple pass variants and gating flags imply regression coverage should include both early and late scheduling configurations.
- Because the pass mutates CFG and EH edges in edge cases, GCC’s internal RTL/CFG verifiers and exception-handling tests are important indirect correctness signals.
