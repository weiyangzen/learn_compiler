# Research: sources/gcc/gcc/config/microblaze/microblaze.cc

## Purpose
`microblaze.cc` is the core GCC backend implementation for Xilinx MicroBlaze. It defines address classification, PIC and TLS legalization, block-move lowering, operand/address printing, calling convention and frame layout, interrupt-aware prologue/epilogue generation, section selection, PIC symbol expansion, move/shift/divide lowering, machine-dependent reorg, and the MicroBlaze target hook table.

## Important APIs/Data Structures
Core data structures:
- `enum microblaze_address_type` classifies legal addresses, including plain register, indexed, symbolic, GOT/PLT, TLS, and text-relative forms.
- `enum microblaze_symbol_type` currently distinguishes general symbols.
- `enum tls_reloc` tracks TLS relocation modes: `TLS_GD`, `TLS_LDM`, `TLS_DTPREL`, `TLS_IE`, `TLS_LE`.
- `struct microblaze_address_info` carries the decoded address shape, base/index regs, offsets, symbol, and TLS info.
- `struct microblaze_frame_info` records total frame size, locals, outgoing args, saved-register area, mask, offsets, and prologue bookkeeping.
- Global backend state includes `microblaze_section_threshold`, `microblaze_no_unsafe_delay`, `microblaze_has_clz`, `microblaze_pipe`, `current_frame_info`, and `microblaze_regno_to_class[]`.

Major APIs include:
- addressing/PIC/TLS: `microblaze_legitimate_address_p`, `microblaze_legitimize_tls_address`, `microblaze_constant_address_p`, `microblaze_legitimate_pic_operand`, `expand_pic_symbol_ref`
- frame and ABI: `compute_frame_size`, `microblaze_initial_elimination_offset`, `microblaze_expand_prologue`, `microblaze_expand_epilogue`, `microblaze_function_arg`
- asm emission: `print_operand`, `print_operand_address`, `microblaze_function_prologue`, `microblaze_function_epilogue`, ctor/dtor emitters
- lowering: `microblaze_expand_move`, `microblaze_expand_shift`, `microblaze_expand_divide`, `microblaze_expand_conditional_branch*`, `microblaze_expand_block_move`
- target configuration: `microblaze_option_override`
- target hook table at the end of the file through `targetm = TARGET_INITIALIZER`

## Control Flow
Several backend pipelines dominate the file.

### Option and CPU configuration
1. `microblaze_option_override` sets the small-data threshold, normalizes `flag_pic`, validates `-mcpu=`, derives pipeline and delay-slot policy from the version string, enables/disables hardware features such as CLZ and reorder support, initializes floating-constant ranges, and seeds punctuation tables.
2. This hook controls later codegen choices, including PIC legality and scheduler behavior.

### Address classification and legalization
1. Address and TLS helpers classify symbolic, register, indexed, and TLS expressions into `microblaze_address_info`.
2. `microblaze_legitimate_address_p` accepts or rejects RTL addresses based on that classification.
3. PIC/TLS legalization helpers create GOT/TLS call sequences when raw symbolic addresses are not directly legal.
4. Final asm emission uses `print_operand_address` to map the classified form into MicroBlaze syntax with suffixes like `@GOT`, `@PLT`, `@TXTREL`, and `@TLSGD`.

### Frame layout and prologue/epilogue
1. `compute_frame_size` inspects call usage, PIC state, interrupt attributes, leafness, outgoing args, and `df_regs_ever_live_p` to build `current_frame_info`.
2. `microblaze_must_save_register` centralizes the save/restore policy, including special cases for PIC register setup, EH return, interrupts, fast interrupts, break handlers, and `save_volatiles`.
3. `microblaze_expand_prologue` may inject a hidden struct-return argument, compute frame size, home varargs registers, subtract the stack frame, save the return address, spill callee-saved and interrupt state through `save_restore_insns`, establish a frame pointer, and initialize the GOT/text base register.
4. `microblaze_expand_epilogue` restores the return address early, optionally resets `sp` from `fp`, restores saved registers and MSR state, pops the frame, and emits the return sequence.

### Asm decoration and sections
1. `microblaze_function_prologue` emits `.ent`, function type directives, labels, `.frame`, and `.mask`.
2. `microblaze_function_end_prologue` optionally emits a stack-check stub.
3. ctor/dtor helpers choose section names and output `.word` references.
4. `microblaze_select_section` and `microblaze_encode_section_info` connect variable/function declarations to small-data and PIC-aware section choices.

### Late machine-dependent reorg
1. `microblaze_machine_dependent_reorg` inserts `wic` instructions when prefetch/runout conditions require it.
2. This happens after earlier lowering, so it is sensitive to final control-flow and instruction placement.

## Dependencies
This file depends heavily on GCC backend subsystems:
- RTL, emit, recog, reload, cgraph, loops, and cfg headers
- varasm, stor-layout, calls, builtins, and output facilities
- target definitions from `target-def.h`

Within the subset, its key visible companions are:
- `microblaze-protos.h` for prototype publication
- `microblaze-c.cc` for frontend builtin definition
- `linux.h` for Linux-specific driver/PIC/TLS policy that matches this backend’s GOT and linker expectations

## Integration Points
- GCC target hook table through extensive `TARGET_*` registrations at file end
- machine description generated patterns like `gen_subsi3`, `gen_set_got`, `gen_return_internal`
- Linux subtarget PIC/TLS behavior via `TARGET_SUPPORTS_PIC` and `TLS_NEEDS_GOT`
- frontend-visible function attributes: `interrupt_handler`, `break_handler`, `fast_interrupt`, `save_volatiles`
- assembler and linker semantics through section selection, global labels, ctor/dtor emission, and thunk output

## Risks
- PIC and TLS paths are intricate; mismatches between address classification, legalization, and asm printing can produce late link failures or silent wrong-code.
- Interrupt and break-handler support alters save/restore policy, stack layout, and return behavior, making unwind/debug correctness fragile.
- `compute_frame_size` and `save_restore_insns` encode ABI-critical ordering assumptions, especially around return-address restore, alloca, and frame-pointer use.
- CPU-version parsing drives feature enablement; unsupported or malformed `-mcpu=` values change backend behavior early and broadly.
- The backend uses many legacy integer flags and side-effectful globals, which increases coupling between passes.
- Machine-dependent reorg inserts extra instructions late, so instruction scheduling and hazard handling regressions can be hard to localize.

## Test/Build Signals
- Successful backend compilation requires all registered `TARGET_*` hooks to type-check and link into `targetm`.
- Good regression coverage should include PIC, TLS, small-data placement, interrupt/break/fast-interrupt functions, varargs, `alloca`, leaf/non-leaf functions, and endianness variants.
- Assembly output should show correct `.frame`/`.mask`, address suffixes, GOT setup, and save/restore order.
- Error and warning paths in `microblaze_option_override` provide direct signals for unsupported PIC, invalid CPU versions, reorder constraints, and multiply-high misuse.
- Internal assertions and fatal address-printing checks offer strong failure signals when address invariants are violated.
