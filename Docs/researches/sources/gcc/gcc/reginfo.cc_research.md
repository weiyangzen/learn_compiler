# Research: sources/gcc/gcc/reginfo.cc

## Purpose
`reginfo.cc` is a central register-information module for GCC RTL. It initializes target hard-register metadata, tracks global/fixed/call-used register sets, provides register-class queries and costs, owns pseudo-register preference tables, runs the `reginfo`/`regscan` passes, and records subreg-mode constraints needed by later RTL passes.

## Important APIs/Data Structures
- Global target/register state:
  - `default_target_hard_regs`, `default_target_regs`
  - `this_target_hard_regs`, `this_target_regs`
  - `global_regs`, `global_reg_set`, `global_regs_decl`
  - `max_regno`
- Initialization snapshots:
  - `initial_fixed_regs`, `initial_call_used_regs`, `initial_reg_alloc_order`, `initial_reg_names`, `int_reg_class_contents`
  - saved copies `saved_fixed_regs`, `saved_call_used_regs`, `saved_reg_names`, `saved_accessible_reg_set`, `saved_operand_reg_set`
- Pseudo allocation preferences:
  - `struct reg_pref { prefclass, altclass, allocnoclass }`
  - `reg_pref`, `reg_info_size`, `max_regno_since_last_resize`
- Subreg-mode tracking:
  - `class simplifiable_subreg`
  - `simplifiable_subregs(...)`
  - `valid_mode_changes`, `valid_mode_changes_obstack`
- Major APIs:
  - register-set init/reinit: `init_reg_sets`, `save_register_info`, `init_reg_sets_1`, `init_reg_modes_target`, `init_regs`, `reinit_regs`
  - register policy/cost: `choose_hard_reg_mode`, `fix_register`, `globalize_reg`, `register_move_cost`, `memory_move_cost`, `memory_move_secondary_cost`
  - pseudo info: `resize_reg_info`, `free_reg_info`, `setup_reg_classes`, `reg_preferred_class`, `reg_alternate_class`, `reg_allocno_class`
  - scanning/mode tracking: `reg_scan`, `reg_scan_mark_refs`, `init_subregs_of_mode`, `valid_mode_changes_for_regno`, `finish_subregs_of_mode`
  - pass entry: `make_pass_reginfo_init`

## Control Flow
The file has several independent but related control paths. Startup register initialization begins with `init_reg_sets`, which converts target macro initializers into hard-reg sets, copies baseline register arrays, and initializes broad accessibility sets. After target command-line processing, `init_reg_sets_1` restores saved baselines, invokes `targetm.conditional_register_usage`, computes class sizes, subclass/superclass/subunion/superunion tables, derives fixed/global/call-invalidated sets, recomputes mode availability tables, and initializes the default function ABI.

Mode initialization continues in `init_reg_modes_target`, which caches `hard_regno_nregs` for every reg/mode pair and picks a representative raw mode for each hard reg via `choose_hard_reg_mode`. `init_regs` and `reinit_regs` wrap these steps for per-target or per-function reconfiguration, with `reinit_regs` also reinitializing IRA/recognition state when target-specific RTL is already active.

The `reginfo` pass itself is small: `reginfo_init` computes `regs_ever_live` through DF if available, clears pseudo preference tables, and forbids further global register declarations. Separate from that, `reg_scan` walks insns and notes, and `reg_scan_mark_refs` propagates pointer-ness and register attributes through SET patterns while recursively scanning RTL.

The remainder of the file supports later consumers. Pseudo preference tables grow through `resize_reg_info` and are filled by `setup_reg_classes`. Subreg validity is tracked by `init_subregs_of_mode`, which scans non-debug insns and partial defs, intersects legal hard-reg sets in `valid_mode_changes`, and exposes results through `valid_mode_changes_for_regno`. `finish_subregs_of_mode` releases this temporary analysis state.

## Dependencies
- Target/backend infrastructure: `target.h`, `tm_p.h`, `function-abi.h`, `regs.h`, `ira.h`, `reload.h`, `recog.h`, `output.h`.
- RTL/dataflow support: `rtl.h`, `df.h`.
- Front-end/pass framework: `tree.h`, `tree-pass.h`.
- Diagnostics: `diagnostic-core.h`.

## Integration Points
- Provides foundational register metadata used across reload, IRA, recognition, ABI handling, and generic RTL passes.
- `globalize_reg` feeds directly into ABI clobber information by marking function ABIs as fully clobbering the chosen global reg where appropriate.
- `reg_scan` and `reginfo_init` are pass-manager-visible hooks used before optimization stages that need pseudo liveness or register attributes.
- `simplifiable_subregs` and `valid_mode_changes_for_regno` expose legality constraints consumed by later subreg-sensitive transformations.
- Cost wrappers (`register_move_cost`, `memory_move_cost`, `memory_move_secondary_cost`) form a target-hook façade used broadly by allocation and reload heuristics.

## Risks
- This file mixes many layers of responsibility, so local changes can have wide backend effects on allocation, ABI clobbers, pointer tracking, and subreg legality.
- Manual synchronization with target macros and hooks is critical; mismatched register array sizes or stale saved-state assumptions would break initialization.
- Global-register handling is delicate: fixed/global/call-used state, diagnostics, and ABI clobber tables must stay consistent across reinitialization.
- `reg_scan_mark_refs` infers pointer-ness conservatively but still encodes semantic assumptions about unique defs, note forms, and address-like RTL patterns.
- Subreg legality caches depend on exact target mode rules and DF partial-def information; errors here can make later mode changes unsound.

## Test/Build Signals
- Strong startup assertions verify that target macro initializers match expected array sizes.
- Successful `init_reg_sets_1` should leave consistent register-class tables, mode availability tables, and ABI clobber sets.
- `reginfo`/`regscan` behavior can be observed in dumps through correct `REG_POINTER`/`REG_ATTRS` propagation and stable pseudo preference tables.
- Reinitialization paths are validated indirectly by targets that switch register usage conventions per function and still compile through IRA/reload/recog successfully.
