# Research: sources/gcc/gcc/config/csky/csky.cc

## Purpose

`csky.cc` is the main GCC back-end implementation file for the C-SKY target. It binds C-SKY-specific target hooks into `targetm`, materializes the architecture/core/FPU tables declared in `.def` files, resolves command-line target options into a concrete ISA bitmap, and implements the behavior that cannot live in machine description patterns alone: ABI lowering, register usage policy, address legitimacy, constant-pool management, prologue/epilogue generation, scheduling and cost modeling, builtins, and assembly emission helpers.

## Important APIs and Data Structures

The file revolves around a few persistent target data structures:

- `struct csky_processors`: canonicalizes a CPU or architecture name, its `enum csky_processor_type`, base architecture, and flattened ISA feature list.
- `struct csky_fpu_desc`: maps `-mfpu=` names to additional ISA feature bits.
- `struct csky_build_target`: the active compile target, including selected core/arch names, preprocessor-visible arch name, base architecture, and an `sbitmap` of enabled ISA features.
- `machine_function`: per-function frame and ABI state stored in `cfun->machine`, including saved-register mask, stack layout offsets, anonymous varargs usage, and encoded function type flags.
- `struct minipool_node` and `struct minipool_fixup`: the constant-pool bookkeeping used by the C-SKY minipool reorganization path.

Major APIs and hook implementations include:

- Target option and feature resolution: `csky_configure_build_target`, `csky_option_override`, `csky_cpu_cpp_builtins`.
- ABI lowering: `csky_function_arg`, `csky_function_arg_advance`, `csky_function_value`, `csky_libcall_value`, `csky_arg_partial_bytes`, `csky_setup_incoming_varargs`, `csky_return_in_memory`.
- Register and reload policy: `csky_conditional_register_usage`, `csky_hard_regno_nregs`, `csky_hard_regno_mode_ok`, `csky_preferred_reload_class`, `csky_secondary_reload`, `csky_spill_class`.
- Addressing and constants: `csky_legitimate_constant_p`, `csky_legitimize_address`, `csky_legitimate_address_p`, `csky_cannot_force_const_mem`, `csky_tls_referenced_p`.
- Prologue/epilogue and unwind support: `csky_layout_stack_frame`, `expand_csky_stack_adjust`, `csky_expand_prologue`, `csky_expand_epilogue`, `csky_output_function_prologue`, `csky_set_eh_return_address`, `csky_dwarf_register_span`.
- Backend heuristics: `csky_rtx_costs`, `csky_sched_issue_rate`, `csky_sched_adjust_cost`, `csky_address_cost`, `csky_register_move_cost`, `csky_memory_move_cost`.
- Front-end integration points: `csky_init_builtins`, `csky_mangle_type`, `csky_init_libfuncs`.

The file also declares `TARGET_GNU_ATTRIBUTES (csky_attribute_table, ...)` to attach C-SKY-specific handling for `naked`, `interrupt`, and `isr` attributes.

## Control Flow

The highest-level initialization flow starts in `csky_option_override`:

1. Allocate `csky_active_target.isa` and synthesize the default target option node.
2. Call `csky_configure_build_target` to select a CPU and/or architecture from `-mcpu=` and `-march=`, infer defaults when unspecified, and merge architecture-level and CPU-level ISA bits.
3. Resolve dependent options such as PIC support, hard-float/FPU selection, `-mdsp`, `-mdiv`, constant-pool use, mini/high-register policies, and multi-register load/store support.
4. Translate the active ISA bitmap into the global boolean feature array `csky_arch_isa_features[]` so machine-description code can test `CSKY_ISA_FEATURE(...)`.
5. Resave normalized options into GCC’s target-option nodes and install GC roots.

Per function, several flows matter:

- Attribute classification begins with `get_csky_current_func_type`, which lazily inspects declaration attributes and caches normal/ISR/FIQ/exception/naked bits in `cfun->machine->func_type`.
- Frame layout starts in `csky_layout_stack_frame`, which computes saved-register masks, outgoing argument areas, local size, and frame offsets.
- `csky_expand_prologue` then emits argument-overflow reservation, optional stdarg register spills, push/pop or `stm` register saves, frame-pointer setup, local/outgoing-area reservation, and PIC GOT setup.
- `csky_expand_epilogue` restores the frame in reverse order, preferring `pop` when legal, otherwise using explicit loads and final stack adjustment before returning.

Instruction selection support is spread across hook implementations:

- ABI hooks decide where arguments and return values live, especially for hard-float ABI and split register/stack arguments.
- Addressing hooks classify valid address forms and rewrite illegal ones into base-plus-offset or literal-pool patterns.
- The machine-dependent reorganization pass manages constant-pool placement for architectures that require compiler-controlled minipools.
- Cost and scheduler hooks dispatch by architecture family (`CK801/802`, `CK803`, `CK807/810`, `CK860`) to tune codegen decisions.

## Dependencies

`csky.cc` depends on nearly every major GCC back-end subsystem:

- Core GCC RTL and target infrastructure: `rtl.h`, `emit-rtl.h`, `recog.h`, `target.h`, `target-def.h`, `tm_p.h`, `insn-attr.h`.
- ABI, calls, and storage helpers: `calls.h`, `varasm.h`, `stor-layout.h`, `libfuncs.h`, `optabs.h`.
- CFG, scheduling, and dataflow support: `cfghooks.h`, `cfgrtl.h`, `df.h`, `sched-int.h`.
- Diagnostics and language hooks: `diagnostic-core.h`, `langhooks.h`, `builtins.h`.
- C-SKY target-local declarations and generated tables: `csky.h`, `csky_opts.h`, `csky_isa.h`, `tm-constrs.h`, `csky_cores.def`, `csky_isa.def`.

It also depends on machine-description patterns and generated attributes not defined in this file. Functions such as `emit_insn (gen_movsi ...)`, `gen_simple_return`, `gen_prologue_get_pc`, and pattern attribute queries like `get_attr_type` only work if `csky.md` and generated backend files stay in sync with this implementation.

## Integration Points

This file is the implementation side of the C-SKY target contract with GCC:

- `struct gcc_target targetm = TARGET_INITIALIZER;` picks up the many `#define TARGET_* ...` overrides established earlier in the file.
- `csky_cores.def` and `csky_isa.def` are included through different macro definitions to build CPU, architecture, FPU, and ISA lookup tables.
- `csky.h` supplies the ABI constants, register numbers, register classes, and target macros consumed throughout the implementation.
- `csky.opt` and generated `csky_opts.h` feed option enums like `TARGET_CPU_*`, `TARGET_FPU_*`, and boolean `TARGET_*` switches used in option override.
- `csky.md` and related pipeline `.md` files consume `csky_arch_isa_features[]` and backend helper functions for pattern predicates, cost modeling, and prologue/epilogue expansion.
- Debug/unwind integration passes through `DEBUGGER_REGNO`, `DWARF_FRAME_REGNUM`, frame-related RTL notes, and the explicit `csky_dwarf_register_span` mapping for VFP registers.

## Risks

- Option interactions are dense and architecture-sensitive. `csky_option_override` hard-codes many constraints, so adding a new core or flag can easily create inconsistent defaults or unsupported combinations.
- Constant-pool placement is correctness-sensitive on `CK801`/`CK802`; the comments explicitly state that compiler-controlled placement is required for correct branch-length accounting and LR save/restore behavior.
- Prologue/epilogue logic is tightly coupled to ABI details, DWARF frame notes, and GDB’s prologue analyzer. `expand_csky_stack_adjust` even preserves specific instruction ordering to keep debugger analysis working.
- The file relies on generated pattern names and attribute types. Drift between this code and `csky.md` can cause failed recognition, bad reload behavior, or silent performance regressions.
- There is at least one suspicious data-definition issue inherited from `csky_cores.def`: the `ck810ft` entry uses internal identifier `ck810ff`, which could break enum/table assumptions if not intentional.
- Several comments mark incomplete areas or future work, such as incomplete FPU/DWARF handling and a `TODO` in option override, which indicates maintenance debt in a central backend file.

## Test/Build Signals

- The strongest build signal is successful GCC backend generation for the C-SKY target: this file depends on generated enums, constraints, and `gen_*` pattern emitters staying consistent.
- Option parsing and configuration are exercised by target option tests covering `-mcpu=`, `-march=`, `-mfpu=`, float ABI combinations, `-mconstpool`, `-msmart`, `-mhigh-registers`, `-fPIC`, and DSP/div defaults.
- ABI regressions should surface in calling-convention, varargs, small-struct return, ISR attribute, and unwinding tests.
- Prologue/epilogue correctness should be visible through DWARF unwind tests, debugger prologue analysis, and exception-handling tests that use `EH_RETURN_STACKADJ_RTX`.
- Cost and scheduling changes should affect code-generation tests across `CK801`, `CK802`, `CK803`, `CK807`, `CK810`, and `CK860`, since `csky_rtx_costs` and `csky_sched_adjust_cost` dispatch by base architecture.
- The file includes `gt-csky.h`, so GC/root correctness is also a build/runtime signal for any changes to target-local persistent state.
