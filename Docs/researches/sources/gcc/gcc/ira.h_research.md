# Research: sources/gcc/gcc/ira.h

## Purpose
`ira.h` is the public interface between GCC's Integrated Register Allocator and the rest of the compiler. It exposes target-specific register-allocation tables, pseudo equivalence tracking, allocator/reload helper APIs, and small inline predicates that other backend code uses without needing IRA internals from `ira-int.h`.

## Important APIs/Data Structures
- Global allocator mode flags:
  - `extern bool ira_use_lra_p;`
  - `extern bool ira_conflicts_p;`
- `struct target_ira`: the central public data table for target-specific allocation facts. Key fields include:
  - `x_ira_hard_regno_allocno_class`
  - allocno/pressure class counts and arrays
  - class translation maps
  - max/min nregs tables per mode
  - `x_ira_memory_move_cost`
  - available hard-register order tables
  - subset/intersection matrices
  - singleton-register lookup
  - `x_ira_no_alloc_regs`
  - prohibited/excluded hard-register sets by class and mode
- Access macros mapping `this_target_ira` fields to short names such as `ira_allocno_classes`, `ira_pressure_classes`, `ira_class_subset_p`, `ira_no_alloc_regs`, and `ira_prohibited_class_mode_regs`.
- `struct ira_reg_equiv_s`: per-pseudo equivalence description with flags `defined_p`, `caller_save_p`, `profitable_p` plus `memory`, `constant`, `invariant`, and `init_insns`.
- Equivalence storage globals:
  - `extern int ira_reg_equiv_len;`
  - `extern struct ira_reg_equiv_s *ira_reg_equiv;`
- Public IRA APIs, including initialization, elimination, pseudo-class setup, equivalence maintenance, spill/reload heuristics, stack-slot reuse, scratch handling, and asm-goto nullification.
- Inline helper `non_spilled_static_chain_regno_p(int regno)`.

## Control Flow
This header does not own runtime control flow, but it defines the call surface that other backend passes use. Typical usage is:
1. Compiler startup or target reconfiguration calls `ira_init_once()` and `ira_init()`.
2. IRA or neighboring passes query target tables through the accessor macros rather than directly touching `target_ira`.
3. During allocation and reload, clients use helpers like `ira_setup_eliminable_regset`, `ira_reassign_pseudos`, `ira_bad_reload_regno`, `ira_reuse_stack_slot`, and scratch-management APIs.
4. Code that tracks pseudo equivalences updates `ira_reg_equiv` through `ira_expand_reg_equiv`, `ira_update_equiv_info_by_shuffle_insn`, and `ira_adjust_equiv_reg_cost`.
5. Small inline logic like `non_spilled_static_chain_regno_p` can be called at decision points without requiring a separate definition unit.

## Dependencies
- Includes `emit-rtl.h`, which supplies `rtx`, `rtx_insn`, `rtx_insn_list`, machine modes, and RTL-related declarations needed by the interface.
- Depends on target register-class enums, hard-register constants, `HARD_REG_SET`, and GCC global context objects such as `cfun`, `crtl`, and `regno_reg_rtx`.
- Function comments explicitly reference implementations in sibling files such as `ira-costs.cc` and `ira-lives.cc`.

## Integration Points
- Acts as the stable contract between IRA implementation files and the wider GCC backend.
- Supports switchable targets through `default_target_ira` plus `this_target_ira`, letting most callers use macro aliases independent of single-target or multi-target builds.
- Exposes reload/LRA cooperation hooks like `ira_reassign_pseudos`, `ira_better_spill_reload_regno_p`, and `ira_bad_reload_regno`.
- Exposes equivalence and scratch utilities that non-IRA code can invoke while still using IRA-owned state.
- The inline `non_spilled_static_chain_regno_p` integrates IRA spill policy with non-local goto and static-chain correctness constraints.

## Risks
- The accessor macros make public state easy to use but also widen the blast radius of incorrect initialization in `ira.cc`.
- `target_ira` contains large parallel tables indexed by register class and mode; off-by-one or stale-target errors would manifest broadly across allocation heuristics.
- Many APIs expose raw pointers, regsets, and regno-based protocols rather than strongly typed wrappers, so misuse is easy if callers violate implicit invariants.
- The inline static-chain predicate reaches into global function state; calling it outside the expected compiler phase could observe inconsistent context.

## Test/Build Signals
- Build failures around undefined IRA symbols usually indicate interface/implementation drift between this header and `ira.cc` or sibling implementation files.
- Type-level correctness is partially enforced by the function signatures here: most APIs use concrete RTL and regset types rather than untyped handles.
- Runtime checking is indirect: callers rely on implementation-side assertions and target-table invariants established by `ira_init()` and `ira_init_once()`.
- Successful switchable-target builds are a practical signal that `default_target_ira`, `this_target_ira`, and the accessor macros remain coherent.
