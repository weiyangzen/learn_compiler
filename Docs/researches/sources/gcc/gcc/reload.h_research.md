# Research: sources/gcc/gcc/reload.h

## Purpose

`reload.h` is the public coordination header for GCC's reload subsystem. It defines the shared data model and target-specific state used by `reload.cc`, `reload1.cc`, and surrounding compiler passes when pseudos, memory operands, and addresses must be transformed into forms that satisfy target register and addressing constraints. The header does not implement reload decisions itself; instead, it standardizes the reload record format, register-equivalence tracking, target caches, and helper declarations that other reload code depends on.

## Important APIs/data structures

- `register_move_cost(machine_mode, reg_class_t, reg_class_t)`, `memory_move_cost(machine_mode, reg_class_t, bool)`, and `memory_move_secondary_cost(machine_mode, reg_class_t, bool)` expose target cost queries that guide whether reloads should use direct register moves, memory traffic, or secondary reload paths.
- `MAX_RELOADS` bounds the number of reload descriptors as `2 * MAX_RECOG_OPERANDS * (MAX_REGS_PER_ADDRESS + 1)`, reflecting that one operand can trigger multiple primary and address-related reloads.
- `enum reload_type` classifies why a reload exists. The values distinguish operand reloads, address-component reloads, secondary address reloads, operand-address reloads for unreloaded operands, and catch-all cases such as `RELOAD_OTHER`. This classification is central to conflict analysis and allocation rules in later reload phases.
- When `GCC_INSN_CODES_H` is available, `struct reload` describes one reload request. Key fields are:
  - `in` / `out`: source and destination RTL expressions.
  - `rclass`, `inmode`, `outmode`, `mode`, `nregs`: register class and mode requirements.
  - `inc`: adjustment for auto-inc/auto-dec addressing forms.
  - `in_reg`, `out_reg`: pseudos or equivalent registers associated with the reload.
  - `regno`, `reg_rtx`: assigned hard register tracking.
  - `opnum`: operand grouping identity.
  - `secondary_in_reload`, `secondary_out_reload`, `secondary_in_icode`, `secondary_out_icode`: explicit representation of secondary reload chains and any instruction patterns used to realize them.
  - Bitfields `optional`, `nocombine`, `secondary_p`, `nongroup`: policy controls for reload coalescing and allocation.
- `extern struct reload rld[MAX_RELOADS]` and `extern int n_reloads` expose the global working set of reload requests accumulated for the current instruction.
- `struct target_reload` stores per-target and potentially per-switched-target reload state:
  - `x_indirect_symref_ok` and `x_spill_indirect_levels` encode which forms of indirect addressing remain valid after spilling.
  - `x_caller_save_initialized_p` tracks whether caller-save support has been prepared.
  - `x_regno_save_mode` caches acceptable save modes per hard register.
  - `x_double_reg_address_ok` caches whether frame-pointer-plus-register addressing is valid by mode.
  - `x_cached_reg_save_code` and `x_cached_reg_restore_code` cache recognized save/restore insn codes so later emission does not depend on re-recognition under potentially invalid addresses.
- `default_target_reload`, `this_target_reload`, and helper macros such as `indirect_symref_ok` abstract whether reload state is global or target-instance-specific under `SWITCHABLE_TARGET`.
- `struct reg_equivs_t` records pseudo-register equivalences discovered before or during reload:
  - `constant` and `invariant` preserve substitution candidates.
  - `memory_loc`, `address`, and `mem` split original memory equivalence into pre-elimination, address-only, and validated memory forms.
  - `alt_mem_list` keeps alternate memory representations.
  - `init` records the initializing instructions that established the equivalence.
- Macros such as `reg_equiv_constant(ELT)` and `reg_equiv_mem(ELT)` provide indexed access through the external `reg_equivs` table expected elsewhere in reload code.

## Control flow

The header implies a staged reload workflow rather than encoding executable control flow directly. Early analysis discovers operand mismatches and appends entries to `rld`, tagging each with a `reload_type`, required register class, modes, and any secondary reload relationship. Register-equivalence information in `reg_equivs_t` lets analysis replace pseudos with constants, invariants, or stack slots when legal, reducing the number of real reload registers required. Allocation-oriented code then consumes `rld` and `n_reloads`, using flags like `optional`, `nongroup`, and `nocombine` to decide which reloads can share registers and which must remain isolated. Finally, target caches in `target_reload` support spill, caller-save, and restore decisions without repeatedly recomputing recognition-dependent properties.

## Dependencies

- The file depends on GCC core types that are declared elsewhere: `machine_mode`, `reg_class_t`, `enum reg_class`, `rtx`, `rtx_expr_list`, `rtx_insn_list`, `poly_int64`, `FIRST_PSEUDO_REGISTER`, `MAX_MACHINE_MODE`, `MAX_MOVE_MAX`, `MIN_UNITS_PER_WORD`, `MAX_RECOG_OPERANDS`, and `MAX_REGS_PER_ADDRESS`.
- `struct reload` is conditionally available only when `GCC_INSN_CODES_H` has been included, because it stores `enum insn_code` fields for secondary reload instruction patterns.
- The `SECONDARY_INPUT_RELOAD_CLASS` and `SECONDARY_OUTPUT_RELOAD_CLASS` macros are aliases layered over an older `SECONDARY_RELOAD_CLASS` target hook when the latter is defined, preserving compatibility with targets that still expose the legacy macro.
- `SWITCHABLE_TARGET` controls whether reload state is indirected through `this_target_reload` or compiled as a single global object.

## Integration points

- `reload.cc` and `reload1.cc` are the primary consumers and producers of the declarations here, as stated in the file header comment.
- Target back ends integrate through move-cost hooks, secondary reload classification macros, hard-register save/restore caches, and addressing-validity flags in `target_reload`.
- Register elimination and operand simplification code integrate through `reg_equivs_t`: comments explicitly mention `find_reloads` and `eliminate_regs_in_insn` as readers or writers of specific equivalence fields.
- Machine description recognition integrates through `enum insn_code` values cached in secondary reload and caller-save fields, tying this header to generated instruction-code metadata.

## Risks

- `MAX_RELOADS` is a fixed compile-time bound. If target complexity or recognition patterns ever exceed the assumption behind the formula, overflow pressure would surface in implementation code that populates `rld`.
- The header exposes mutable global state (`rld`, `n_reloads`, target reload caches, and the external `reg_equivs` table accessed by macros). That design couples reload phases tightly and increases the risk of stale state or ordering bugs across passes.
- Several semantics are carried by comments and conventions rather than stronger typing. Examples include `inc` being undefined outside auto-inc/auto-dec cases, `reg_rtx == 0` signaling deferred allocation, and `opnum` being a grouping key that is only “currently” equal to the operand number. Misinterpreting these conventions can produce subtle backend bugs.
- Conditional compilation around `GCC_INSN_CODES_H` means inclusion order matters. Code that expects `struct reload` without the generated insn-code header will fail at compile time.
- Compatibility macros for `SECONDARY_RELOAD_CLASS` suggest a legacy integration surface; target ports can diverge in behavior if they rely on older macro semantics rather than newer split input/output hooks.

## Test/build signals

- Successful compilation of any unit including this header requires the surrounding GCC type universe and generated insn-code headers to be present in the expected order. In practice, build failures around unknown `rtx`, `machine_mode`, or `enum insn_code` types would immediately expose include-order or configuration mismatches.
- The `#ifdef GCC_INSN_CODES_H` gate is a direct build signal that some translation units intentionally include `reload.h` before generated insn metadata, while others need the full `struct reload` definition.
- The comments referencing `find_reloads` and `eliminate_regs_in_insn` indicate natural regression surfaces: tests that stress secondary reloads, auto-increment addressing, caller-save generation, and pseudo-to-memory equivalences are the most likely to detect behavioral regressions in code using this interface.
- No standalone tests or executable logic live in the header itself, so validation is necessarily indirect through GCC reload, reload allocation, and target code-generation test coverage.
