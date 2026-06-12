# Research: sources/gcc/gcc/config/pa/pa.h

## Purpose
This is the core GCC target configuration header for PA-RISC/HPPA. It establishes the base ABI, data-layout, calling convention, addressing, assembler output, exception-unwind encoding, and profiling rules that PA subtargets inherit and selectively override.

## Important APIs/Data Structures
- `machine_function`: per-function target state, currently tracking whether `.NSUBSPA` has been emitted.
- `struct hppa_args`: cumulative argument-scanning state with `words`, `nargs_prototype`, `incoming`, and `indirect`.
- External interfaces referenced here include `pa_compute_frame_size`, `pa_initial_elimination_offset`, `pa_return_addr_rtx`, `pa_output_ascii`, `pa_select_section`, `pa_adjust_insn_length`, `pa_output_function_prologue`, `hppa_profile_hook`, `hppa_pic_save_rtx`, and `pa_get_deferred_plabel`.
- Key target macros include register numbers, elimination policy, `ASM_PREFERRED_EH_DATA_FORMAT`, `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`, `TARGET_CPU_CPP_BUILTINS`, `TARGET_OS_CPP_BUILTINS`, `INIT_CUMULATIVE_ARGS`, `FUNCTION_PROFILER`, and the large assembler formatting hooks.

## Control Flow
- Compile-time target selection starts with feature toggles such as `TARGET_64BIT`, `TARGET_ELF32`, `TARGET_ELF64`, `TARGET_SOM`, and HP-UX version predicates. Subtarget headers override these defaults.
- Front-end integration flows through preprocessor builtin macros and default specs, so `-march` and `-mschedule` defaults are injected before code generation.
- Call lowering is driven by `struct hppa_args`, `INIT_CUMULATIVE_ARGS`, stack-space rules, register parameter space rules, and elimination offsets. Those macros steer GCC’s generic call expansion into PA-specific register/stack placement.
- Exception handling chooses encoding through `ASM_PREFERRED_EH_DATA_FORMAT`, then special-cases pcrel emission via `ASM_MAYBE_OUTPUT_ENCODED_ADDR_RTX`.
- Final assembly output routes through many PA-specific helpers for labels, symbol refs, case vectors, aligned storage, and operand/address printing.

## Dependencies
- Depends heavily on GCC core target infrastructure: RTL constructors, DWARF/EH encoding constants, reload, profiling, and call/section hooks.
- Assumes register-set details from subtarget register headers such as `pa32-regs.h` or `pa64-regs.h`.
- Uses runtime/ABI helpers implemented elsewhere in the PA backend, especially `pa.cc` and machine descriptions.
- Interacts with assembler/linker capabilities through macros such as `TARGET_GAS`, `TARGET_HPUX`, TLS support, and PIC conventions.

## Integration Points
- Base header for PA OS/ABI overlays like `som.h`, `pa32-linux.h`, and `pa64-hpux.h`.
- Supplies defaults consumed by GCC generic passes through `targetm`-style macros and legacy tm.h hooks.
- Integrates with DWARF unwinding, profiling insertion, libgcc trampoline generation, and section selection logic.
- Controls how function pointers, jump tables, and exception metadata are materialized, so linker and debugger behavior depend on it.

## Risks
- Many behaviors are macro-driven and architecture-version-dependent; subtle overrides can change ABI without local visibility.
- EH encoding logic is split across GAS/HP-UX/SOM cases and is sensitive to linker/runtime relocation constraints.
- Calling-convention comments note historical ABI irregularities for prototype vs indirect calls, making regressions easy if helper implementations drift.
- Hardcoded register conventions and alignment tradeoffs are tightly coupled to runtime expectations and debuggers.

## Test/Build Signals
- Clear build-time signals are the feature macros and default specs for `-march`, `-mschedule`, PIC, TLS, and debugging format.
- Profiling support is explicitly routed through `PROFILE_HOOK`, `PROFILE_BEFORE_PROLOGUE`, and `NO_PROFILE_COUNTERS`, so profiling-enabled builds exercise this file.
- EH/unwind and assembler-output regressions would show up in PA target bootstrap, libgcc unwinder tests, and assembly comparison tests.
