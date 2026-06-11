# Research: sources/binutils-gdb/gas/config/tc-i386-ginsn.c

Source group: `group-000183-c5ddccf35026`
Grouped report: `Docs/researches/groups/group-000183-c5ddccf35026_research.md`

## `sources/binutils-gdb/gas/config/tc-i386-ginsn.c`
Purpose: x86-64-specific lowering from parsed machine instructions in global `i` state into generic GAS instruction nodes (`ginsnS`) for SCFI-oriented analysis. The top-level dispatcher is `x86_ginsn_new(insn_end_sym, gmode)`, which only supports `GINSN_GEN_SCFI` and rejects APX/REX2/EVEX APX encodings up front.

Important symbols/configuration: `x86_scfi_callee_saved_p()` encodes the System V AMD64 callee-saved DWARF register set; `ginsn_opsize_prefix_p()` resolves effective stack-op width from legacy prefixes vs `REX.W`; `ginsn_dw2_regnum()` maps `reg_entry` values to DWARF register numbers, including hacky recursive normalization of byte/word/dword aliases via `i386_regtab` ordering and dummy fallbacks for `RegIP`/`RegIZ`. Core per-op helpers include `x86_ginsn_addsub_*`, `x86_ginsn_alu_imm`, `x86_ginsn_move`, `x86_ginsn_lea`, `x86_ginsn_jump`, `x86_ginsn_indirect_branch`, `x86_ginsn_enter`, and `x86_ginsn_leave`. Unhandled classification is centralized in `x86_ginsn_unhandled()` with error classes for CFG, implicit stack ops, and writes to `REG_SP`/`REG_FP`.

Dependencies: relies heavily on assembler-global decode state `i`, target metadata like `flag_code`, `object_64bit`, `REG_SP`, `REG_FP`, `SPACE_BASE`, `SPACE_0F`, register table `i386_regtab`, expression nodes (`X_op`, `O_constant`, `O_symbol`), and the generic ginsn constructors such as `ginsn_new_add`, `ginsn_new_mov`, `ginsn_new_store`, `ginsn_new_other`, plus `ginsn_link_next()` and `ginsn_set_where()`.

Integration role: this is the bridge from x86 opcode decoding to the generic instruction stream consumed by SCFI machinery. It translates stack-manipulating, control-flow, save/restore, and selected SP/FP-affecting operations into normalized ginsns, while deliberately skipping or downgrading many instructions to `GINSN_TYPE_OTHER` if exact modeling is unnecessary or impossible for current SCFI needs.

Risks: multiple comments mark intentional information loss or representation limits, especially for symbol operands, combined base+index addressing, LEA scaling, and indirect branches. `ginsn_dw2_regnum()` depends on `i386_regtab` relative ordering and recursive alias stepping, so register-table changes could silently break mapping. Some paths use dummy RSI for missing/zero index/base, which is acceptable for current SCFI exclusion logic but imprecise. `x86_ginsn_leave()` appears to call `ginsn_set_where(ginsn_next)` twice, including after creating `ginsn_last`; that looks like a likely copy/paste bug in location tagging. APX is rejected conservatively, so future ISA enablement requires explicit work.

Study notes: read this as a policy file, not a full semantic model. The switch in `x86_ginsn_new()` defines which x86 instructions are considered mandatory for SCFI correctness. The unhandled flow is as important as the handled flow: safe skips, downgraded `OTHER`, and hard errors together define the SCFI soundness boundary.
