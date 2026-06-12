# Research: sources/gcc/gcc/config/microblaze/microblaze-protos.h

## Purpose
This header is the public prototype surface for the MicroBlaze backend. It declares the helper functions implemented in `microblaze.cc` and `microblaze-c.cc` that are consumed by target macros, machine descriptions, and generic GCC subsystems.

## Important APIs/Data Structures
The declarations cluster into several backend areas:
- address/PIC/TLS: `pic_address_needs_scratch`, `microblaze_constant_address_p`, `microblaze_legitimate_address_p`, `microblaze_legitimate_pic_operand`, `microblaze_tls_referenced_p`, `microblaze_cannot_force_const_mem`, `microblaze_subword_address`
- prologue/epilogue/ABI: `microblaze_expand_prologue`, `microblaze_expand_epilogue`, `microblaze_can_use_return_insn`, `microblaze_return_addr`, `microblaze_initial_elimination_offset`, `init_cumulative_args`
- branching/arithmetic expansion: `microblaze_expand_shift`, `microblaze_expand_divide`, `microblaze_expand_conditional_branch*`
- block move and move lowering: `expand_block_move`, `microblaze_expand_block_move`, `microblaze_expand_move`
- operand printing and asm helpers: `print_operand`, `print_operand_address`, `microblaze_declare_object`, `microblaze_asm_output_ident`
- attribute/introspection helpers: `microblaze_is_interrupt_variant`, `microblaze_is_break_handler`, `microblaze_break_function_p`
- EH and allocation helpers: `microblaze_eh_return`, `microblaze_order_regs_for_local_alloc`
- C front end builtin hook: `microblaze_cpp_define`

The header includes `tree.h` for `ERROR_MARK`, needed by the defaulted `code_helper` parameter in `microblaze_legitimate_address_p`.

## Control Flow
There is no executable logic, but the declarations define the callable contract used by:
1. target hook registrations in `microblaze.cc`
2. MD pattern helpers referenced during RTL expansion/final emission
3. frontend builtin installation through `microblaze_cpp_define`

## Dependencies
Implicit dependencies include GCC core types:
- `rtx`, `machine_mode`, `FILE`, `tree`, `CUMULATIVE_ARGS`
- `code_helper = ERROR_MARK` for address validation hooks

Within this subset, the implementations live in `microblaze.cc` and `microblaze-c.cc`.

## Integration Points
- `linux.h` and other subtarget headers can rely on these declarations indirectly through the target backend
- GCC middle-end and final asm emission invoke many of these helpers via `TARGET_*` hooks or MD-generated code
- frontend preprocessing uses `microblaze_cpp_define`

## Risks
- The declarations are broad and manually curated, so signature drift is a real maintenance risk.
- Mixed use of `int` and `bool` for predicate-like functions reflects older code style and can obscure intent.
- The defaulted `code_helper` parameter requires C++ compilation context consistency.

## Test/Build Signals
- Compile/link success for the MicroBlaze backend is the main signal.
- Hook registration in `microblaze.cc` provides coverage for many of these declarations; a mismatch would usually fail at compile time.
- No local diagnostics or tests exist in the header itself.
