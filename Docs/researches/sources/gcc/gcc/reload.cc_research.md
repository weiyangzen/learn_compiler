# Research: sources/gcc/gcc/reload.cc

## Purpose

`reload.cc` is the operand-scanning half of GCC's legacy reload pass. Its job is to inspect one RTL instruction at a time, detect operands and addresses that cannot legally remain in their current pseudo, hard-register, constant, or memory form, and record the reload actions that `reload1.cc` will later realize with concrete hard registers and emitted move instructions. The file also tracks exact substitution sites so the chosen reload registers can be spliced back into the instruction once allocation decisions are made.

The top-level file comment and the implementation confirm a narrow contract with `reload1.cc`: callers initialize reload state, call `find_reloads` to populate the per-insn reload table, choose hard registers externally, then call `subst_reloads` to rewrite the instruction (`sources/gcc/gcc/reload.cc:20-84`, `2614-4622`, `6260-6322`). In practice this makes `reload.cc` the analysis and bookkeeping stage for reload legality, operand matching, address repair, secondary reload synthesis, and replacement tracking.

## Important APIs and Data Structures

### Global reload state

- `n_reloads` and `rld[MAX_RELOADS]` hold the discovered reload requirements for the current instruction (`132-133`).
- `n_earlyclobbers` and `reload_earlyclobbers[]` cache operands that must be treated as early-clobber conflicts (`136-138`).
- `replace_reloads`, `replacements[]`, and `n_replacements` drive deferred rewriting when `find_reloads(..., replace=1, ...)` is used (`142-163`).
- `secondary_memlocs` and `secondary_memlocs_elim` cache stack slots used to shuttle values through memory when register-to-register copies require an intermediate memory step (`175-184`, `557-624`).
- `this_insn`, `this_insn_is_asm`, `hard_regs_live_known`, and `static_reload_reg_p` provide per-insn context shared across helpers (`189-203`).

### Local helper structures

- `struct replacement` records a pointer to rewrite, the reload index that supplies the value, and the machine mode that the replacement must preserve (`153-160`).
- `struct decomposition` describes the register span or memory slice touched by an operand so early-clobber and overlap checks can reason about aliasing conservatively (`166-173`, `2390-2583`).

### Entry points and major helper APIs

- `find_reloads` is the main analysis entry point. It scans constraints, explores alternatives, requests operand/address reloads, merges compatible reloads, and finalizes reload modes and counts (`2614-4622`).
- `push_reload` records a single logical reload, including in/out forms, class and mode requirements, optionality, and any secondary reload chain (`952-1634`).
- `push_secondary_reload`, `secondary_reload_class`, `scratch_reload_class`, `get_secondary_mem`, and `clear_secondary_mem` implement target-driven secondary reload handling for awkward register-class transfers (`313-624`).
- `find_reloads_toplev`, `find_reloads_address`, `find_reloads_address_1`, `find_reloads_address_part`, and `find_reloads_subreg_address` recursively repair operands and addresses, especially around eliminated pseudos, subregs, autoinc, and invalid addressing modes (`4678-6250`).
- `subst_reloads`, `copy_replacements`, `move_replacements`, and `find_replacement` apply or propagate the deferred substitutions once reload registers are chosen (`6260-6433`).
- `find_equiv_reg` searches backward for an already-available hard register holding the desired value, subject to clobber, call, volatility, and alias safety checks (`6682-7114`).
- `regno_clobbered_p`, `earlyclobber_operand_p`, `safe_from_earlyclobber`, `refers_to_regno_for_reload_p`, and `reg_overlap_mentioned_for_reload_p` provide the hazard predicates used throughout reload construction (`2112-2583`, `6436-6631`, `7199-7245`).

## Control Flow

`find_reloads` starts by resetting per-insn state, handling special cases such as `asm goto`, disabling output reloads for jumps/calls, and clearing any cached eliminated secondary-memory forms (`2614-2707`). It then extracts the instruction operands and constraints from `recog_data`, computes operand usage classes from constraint syntax (`=`, `+`, `%`, matching digits), and snapshots operand-equality relationships before any rewrite can disturb them (`2724-2818` and following logic inside `find_reloads`).

The next phase walks each operand and normalizes it before alternative scoring. Memory operands and address operands are sent through `find_reloads_address`; `SUBREG`, `PLUS`, unary address-like expressions, and pseudos with `reg_equiv_*` information are handled by `find_reloads_toplev`; constant-equivalent pseudos may be rewritten directly; and preferred register classes are gathered for remaining pseudos (`2840-2992` within `find_reloads`, plus `4678-6250`). This phase is where reload.cc folds in frame/elimination effects and may emit temporary `USE` notes so downstream inheritance/deletion logic can still see the original pseudo relationships.

After normalization, `find_reloads` scores each enabled constraint alternative, optionally trying both operand orders for a commutative pair. For each operand in an alternative it decides whether the current form already satisfies the constraint, whether a constant pool reference is allowed, whether the operand must be forced through memory, and whether a reload is possible or forbidden. It records early-clobber pressure, rejects impossible alternatives, and chooses the least-cost viable alternative by counting reload losers plus constraint penalties (`2999-4300` region inside `find_reloads`).

Once an alternative is chosen, `find_reloads` materializes the needed reload requests by calling `push_reload` for operands, matching operands, and address components. It may also emit `USE` or `CLOBBER` notes when an operand remains in memory or stack-slot form but still needs reload-inheritance visibility (`4300-4470` within `find_reloads`). It then applies any operand substitutions requested by the analysis pass, duplicates substitutions into `MATCH_DUP` sites, and abandons reloads entirely if an asm error path replaced the insn with a synthetic `USE` (`4470-4535`).

The tail of `find_reloads` is a cleanup and normalization phase. It calls `combine_reloads`, merges compatible address reloads, rewrites `when_needed` classifications when operand-level reload decisions changed the sharing constraints, performs additional merge opportunities, computes final `mode` and `nregs` for each reload, and opportunistically reuses the destination hard register for simple input reload moves (`4535-4622`).

Below that entry point, operand recursion is split deliberately:

- `find_reloads_toplev` handles whole-operand rewriting, especially pseudo-to-constant and pseudo-to-memory substitutions (`4678-4814`).
- `find_reloads_address` handles whole addresses, first checking legitimate-address fast paths, then progressively repairing invalid forms such as pseudos with memory equivalences, nested `MEM`, large stack offsets, indexed sums, eliminable registers, and indirect/autoincrement patterns (`4885-5497`).
- `find_reloads_address_1` descends into address subexpressions and decides which exact subpart must be copied into a base or index register, handling autoincrement, extension/truncate wrappers, `MEM`, `REG`, `SUBREG`, and nested expressions (`5508-6098`).
- `find_reloads_address_part` is the leaf helper that forces illegitimate constants through memory before finally issuing `push_reload` for the selected address fragment (`6100-6147`).
- `find_reloads_subreg_address` attempts an optimization: replace a pseudo subreg by a narrower or wider memory reference directly, only falling back to ordinary reloads when address-mode or paradoxical-subreg constraints make that unsafe (`6149-6250`).

Finally, once `reload1.cc` has assigned `rld[i].reg_rtx`, `subst_reloads` walks the recorded replacement pointers and swaps in the chosen hard registers, adjusting mode with `reload_adjust_reg_for_mode` if needed (`6260-6322`, `7246-7259`).

## Dependencies

The file is tightly coupled to GCC's RTL and target back-end infrastructure through its include set: `rtl.h`, `recog.h`, `reload.h`, `addresses.h`, `regs.h`, `ira.h`, `target.h`, `backend.h`, `df.h`, `optabs.h`, and `function-abi.h` are all used directly in the logic (`90-108`).

Key dependency classes visible in the implementation are:

- Target hooks and target-specific predicates: `targetm.secondary_reload`, `targetm.secondary_memory_needed`, `targetm.secondary_memory_needed_mode`, `targetm.hard_regno_mode_ok`, `targetm.class_likely_spilled_p`, `targetm.legitimate_constant_p`, `targetm.preferred_reload_class`, `targetm.addr_space.legitimate_address_p`, and `targetm.cannot_force_const_mem` (`110-117`, `313-624`, `2164-2177`, `6100-6147`).
- RTL recognition and constraints: `extract_insn`, `recog_data`, `recog_memoized`, `constrain_operands`, `lookup_constraint`, `insn_extra_address_constraint`, `insn_extra_memory_constraint`, `insn_operand_matches`, and `insn_data[]` (`530-549`, `882-916`, `2614-4622`, `4624-4673`).
- Register allocation metadata: `reg_renumber`, `reg_equiv_constant`, `reg_equiv_memory_loc`, `reg_equiv_mem`, `reg_equiv_address`, `reg_preferred_class`, `reg_alternate_class`, and `ira_reg_class_max_nregs` (`952-1634`, `2614-4622`, `4678-6250`).
- CFG/ABI side information: `find_reg_note`, `add_reg_note`, `CALL_INSN_FUNCTION_USAGE`, `insn_callee_abi`, and `function_abi::clobbers_reg_p` (`4470-4499`, `6682-7114`).
- Stack/local storage helpers: `assign_stack_local`, `eliminate_regs`, `replace_equiv_address_nv`, and `adjust_address_nv` (`557-620`, `4817-4843`).

## Integration Points

The strongest integration point is with `reload1.cc`, as stated explicitly in the file header and reflected by the shared global tables. `reload.cc` only discovers and records reload needs; another stage chooses registers, emits moves, and then calls back into `subst_reloads` to rewrite the insn (`20-84`, `6260-6322`).

The file also integrates directly with GCC's machine description and target hook layer. Constraint alternatives, operand predicates, extra memory/address constraints, secondary reload hooks, register-class sizing, and address legitimacy checks all come from target-provided data or hooks. In effect, `reload.cc` is the generic solver that interprets target rules rather than owning the legality rules itself (`313-624`, `2164-2177`, `2614-4622`, `4624-4673`).

Another important integration point is reload inheritance and note maintenance. Several paths emit synthetic `USE` or `CLOBBER` insns/notes when pseudos are replaced by stack slots or equivalent memory so that later passes can still recognize value flow and delete or inherit reloads correctly (`2917-2943`, `4708-4728`, `5039-5065`, `6241-6247`). `update_auto_inc_notes` and `regno_clobbered_p` similarly keep `REG_INC`/clobber semantics aligned with any address reload transformations (`5465-5506`, `7199-7245`).

`find_equiv_reg` is also shared beyond the reload pass itself; the implementation comment notes that `jump.cc` uses it too (`6682-6698`). That makes its alias/clobber model a broader compiler utility, not a purely private helper.

## Risks

- The file relies on large amounts of mutable global state (`n_reloads`, `rld`, `replacements`, `this_insn`, `static_reload_reg_p`), making correctness heavily dependent on strict call ordering and per-insn reinitialization (`132-203`, `2614-2645`). Any missed reset or unexpected reentrancy would corrupt analysis.
- Address legality repair is intentionally heuristic and target-sensitive. Comments repeatedly note cases that are conservative, incomplete, or handled through conventions with target hooks rather than formal proof, especially around secondary reloads, indirect memory, paradoxical subregs, and multi-reload address conflicts (`313-411`, `4885-5497`, `6149-6250`).
- The file mutates operands while analyzing them. Even though this is documented behavior, it creates coupling with recognition, notes, and duplicate operands; subtle bugs can appear if a transformation changes sharing, mode interpretation, or label-note bookkeeping (`48-77`, `4470-4515`, `6328-6379`).
- `find_equiv_reg` performs a bounded backward scan with many hazards that invalidate reuse: calls, volatile insns, memory writes, autoinc notes, setjmp markers, and stack-pointer instability (`6682-7114`). Changes to note generation or ABI clobber modeling could silently affect whether reload inheritance succeeds or regresses.
- Early-clobber and overlap logic uses conservative structural decomposition instead of full alias analysis (`2390-2583`, `6436-6631`). That is appropriate for safety, but it can inflate reload pressure or reject reuse opportunities on complex memory expressions.
- Several comments call out limitations in existing infrastructure, such as only supporting three-operand secondary reload patterns and relying on follow-up passes to avoid rare conflict configurations (`365-381`, `4550-4596`). Those constraints are maintenance hotspots when adding new target patterns.

## Test/Build Signals

The source itself exposes several signals about how this code is expected to fail or be validated:

- It is assertion-heavy. `gcc_assert` and `gcc_unreachable` guard invariants around secondary reload forms, scratch operand shapes, class discovery, operand matching, and replacement safety. A checking build is expected to catch many internal contract violations early (`365-381`, `547-549`, `682-687`, `2289-2378`, `6269-6318`).
- There is dedicated debug output via `debug_reload_to_stream` and `debug_reload`, which dump the final reload table including modes, classes, optionality, secondary chains, and selected hard registers (`7280-7378`). That is the main built-in observability hook when debugging reload decisions.
- Some comments explicitly reference historical test sensitivity, such as the disabled `DEBUG_RELOAD` consistency checks being too slow for `gcc.c-torture/compile/limits-fnargs.c` (`88-89`, `6268-6294`). That indicates compile-only torture coverage is a relevant signal for this codepath.
- The implementation emits user-facing diagnostics for unsupported `asm goto` output combinations and then rewrites the offending insn (`2646-2660`). That error path is a concrete behavior worth preserving in build/test coverage.
- Because legality is driven by machine constraints and target hooks, meaningful validation is inherently target-dependent. Build signals therefore come less from standalone unit tests and more from successful target compiler builds, RTL checking builds, and broad compile/regression suites that exercise reload, address elimination, autoincrement addressing, and inline asm constraints.
