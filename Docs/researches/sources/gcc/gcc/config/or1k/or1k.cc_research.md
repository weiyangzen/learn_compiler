# Research: sources/gcc/gcc/config/or1k/or1k.cc

## Purpose
This is the main GCC backend implementation file for OpenRISC. It defines OR1K-specific frame layout, ABI lowering, PIC/TLS address legalization, operand printing, atomic expansion, thunk emission, and target-hook registration through `targetm`.

## Important APIs/data structures
- `machine_function`: per-function state tracking saved-register area size, local size, outgoing-arg size, total frame size, and placeholders for GOT/profiling setup.
- Frame/entry helpers: `or1k_option_override`, `or1k_compute_frame_layout`, `or1k_expand_prologue`, `or1k_expand_epilogue`, `or1k_initial_elimination_offset`, `or1k_expand_eh_return`.
- Addressing and symbol lowering: `or1k_legitimate_address_p`, `or1k_legitimize_address_displacement`, `or1k_legitimize_address_1`, `or1k_delegitimize_address`, `or1k_tls_symbolic_operand`, `or1k_tls_call`.
- ABI/call helpers: `or1k_function_arg`, `or1k_function_arg_advance`, `or1k_function_value`, `or1k_libcall_value`, `or1k_pass_by_reference`, `or1k_return_in_memory`, `or1k_expand_call`, `or1k_function_ok_for_sibcall`.
- Assembly emission helpers: `or1k_print_operand_address`, `or1k_print_operand`, `print_reloc`, `or1k_output_mi_thunk`.
- Atomic lowering helpers: `or1k_adjust_atomic_subword`, `or1k_finish_atomic_subword`, and the compare-exchange/exchange/op expander families.
- Final registration block remaps many `TARGET_*` hooks and ends with `struct gcc_target targetm = TARGET_INITIALIZER`.

## Control flow
Startup flow begins with `or1k_option_override`, which installs `or1k_init_machine_status` so each function gets a cleared `machine_function`. During expansion, `TARGET_COMPUTE_FRAME_LAYOUT` populates frame sizes, then prologue/epilogue emitters use that cached state to adjust `sp`, save/restore registers, and splice or remove deferred GOT setup.

Addressing flow is centered on `or1k_legitimize_address_1`. It classifies raw addresses into register, absolute symbol, PIC local/global symbol, or one of several TLS models, then emits the required `HIGH`/`LO_SUM`, GOT, GOTOFF, or `__tls_get_addr` sequence. The inverse `or1k_delegitimize_address` strips some of that back for debug friendliness and assembler compatibility.

Call/ABI flow uses cumulative integer argument state to allocate up to six argument registers (`r3`-`r8`), passes aggregates and values larger than 64 bits by reference, returns scalars in `r11`/`r12`, and forces memory return for types larger than two words. `or1k_expand_call` also keeps PIC state live for PLT calls and explicitly models LR clobbering for non-sibling calls.

Atomic control flow is loop-based. Word and subword compare-and-swap, exchange, and fetch-op expanders emit load-locked/store-conditional retry loops, with subword operations first widened to aligned `SImode` memory and then masked and shifted back to the requested mode.

## Dependencies
- Includes core GCC backend infrastructure: RTL, trees, calling, optabs, DF/liveness, alias analysis, target hooks, and final target definition support.
- Relies on OR1K macros and register numbering from `or1k.h` and exported declarations from `or1k-protos.h`.
- Uses generated instruction helpers such as `gen_frame_addsi3`, `gen_set_got`, `gen_load_locked_si`, and `gen_store_conditional_si`, so it is tightly coupled to the OR1K machine description.
- Uses generic libm accuracy helpers and optional glibc tuning in `or1k_libm_function_max_error`.

## Integration points
- Provides implementations for target macros declared in `or1k.h` and function declarations in `or1k-protos.h`.
- Binds into GCC through `TARGET_*` hook overrides near the end of the file.
- Interacts with DWARF/unwind consumers via CFA notes, `RETURN_ADDR_RTX`, and EH return stack adjustment.
- Integrates with profiling by staging `_mcount` argument setup before deferred PIC-register initialization.
- Supports nested functions and C++ thunks via `or1k_trampoline_init` and `or1k_output_mi_thunk`.

## Risks
- Prologue/epilogue logic is sensitive to large frame sizes, frame-pointer requirements, `alloca`, and EH-return conventions; mistakes here can corrupt unwind info or saved registers.
- PIC/TLS legalization is the densest logic in the file. Incorrect classification of local/global/TLS symbols or code-model assumptions would break relocation emission or runtime address resolution.
- Atomic subword lowering intentionally widens accesses outside the original object bounds; aliasing and volatility are partially preserved, but this remains a fragile area for correctness.
- `or1k_is_cmov_insn` and `TARGET_NOCE_CONVERSION_PROFITABLE_P` infer profitability from a narrow RTL shape, which can become stale if instruction patterns change.
- `or1k_trampoline_init` emits raw instruction words and notes that icache flushing still needs to happen there, so nested-function trampolines carry architectural risk.

## Test/build signals
- Build signals include successful generation and compilation of OR1K insn emitters, no unresolved `gen_*` helpers, and no type mismatches with `or1k-protos.h`.
- Functional signals would come from OR1K prologue/epilogue tests, PIC/TLS relocation tests, varargs/ABI call tests, EH unwind tests, and atomic builtin tests.
- The file contains explicit internal assertions (`gcc_assert`, `gcc_unreachable`, `gcc_checking_assert`) that act as debug-build guards around register allocation, displacement splitting, and symbol classification paths.
