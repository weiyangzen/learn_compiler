# Chunk Research: chunk_4f8ad10b156d_0002

Source path: `sources/gcc/gcc/config/alpha/alpha.cc`  
Line range: 9324-10840

## Scope

This chunk covers the tail of RTL trap-shadow expression summarization, the Alpha trap-shadow insertion pass body, EV4/EV5 instruction grouping and alignment padding helpers, Alpha machine-dependent reorg workarounds, assembler/section startup helpers, OpenVMS linkage helpers, final register/mode/fenv target hooks, and the `targetm` hook table initialization.

## APIs and Entry Points

- `alpha_handle_trap_shadows()` is the implementation called by the earlier `trap_shadows` RTL pass. It scans the current function's RTL stream and inserts `trapb` instructions when Alpha trap precision and exception-safety rules require them.
- `alphaev4_insn_pipe()` and `alphaev5_insn_pipe()` classify recognized Alpha instructions into processor-specific issue slots from `get_attr_type()` and `get_attr_length()`.
- `alphaev4_next_group()` and `alphaev5_next_group()` consume RTL instructions into one issue group, returning the next unconsumed instruction plus group slot mask and byte length.
- `alphaev4_next_nop()` and `alphaev5_next_nop()` choose a padding instruction (`nop`, `fnop`, or `unop`) that fills a free issue slot for the active processor model.
- `alpha_align_insns_1()` is the generic alignment-padding loop parameterized by the processor-specific group scanner and NOP chooser. `alpha_align_insns()` dispatches it for EV4 or EV5.
- `alpha_pad_function_end()` inserts an `unop` after sibling or noreturn calls immediately followed by an explicit GP-load sequence.
- `alpha_reorg()` is installed as `TARGET_MACHINE_DEPENDENT_REORG`; it runs the GP-load linker-relaxation workaround and appends an `unop` after a terminal trap instruction.
- `alpha_file_start()` emits Alpha assembler mode directives at file start.
- ELF helpers include `alpha_elf_reloc_rw_mask()`, `alpha_elf_select_rtx_section()`, and `alpha_elf_section_type_flags()`.
- `alpha_arg_type()`, `alpha_arg_info_reg_val()`, `alpha_use_linkage()`, `alpha_write_one_linkage()`, `alpha_write_linkage()`, `vms_asm_named_section()`, `vms_asm_out_constructor()`, and `vms_asm_out_destructor()` are OpenVMS-specific or conditionally stubbed linkage/ABI helpers.
- `alpha_init_libfuncs()`, `alpha_conditional_register_usage()`, `alpha_canonicalize_comparison()`, `alpha_atomic_assign_expand_fenv()`, `alpha_hard_regno_mode_ok()`, `alpha_modes_tieable_p()`, `alpha_can_change_mode_class()`, and `alpha_c_mode_for_floating_type()` implement target hooks or hook callees.
- The final macro block maps many GCC target hooks to Alpha implementations, ending with `struct gcc_target targetm = TARGET_INITIALIZER;` and inclusion of `gt-alpha.h`.

## Control Flow

The first visible line finishes `summarize_insn()`, whose earlier body recursively walks RTL and accumulates integer-register, FP-register, and memory use/definition masks in `shadow_summary`. `alpha_handle_trap_shadows()` initializes an empty shadow and scans `get_insns()` linearly. Exception region begin/end notes update `exception_nesting`; epilogue notes, returns, branches, calls, labels, and unsafe instruction summaries can close a pending trap shadow. Closing normally emits `gen_trapb()` before the current instruction and tags both the inserted trap barrier and current instruction with `TImode`; a bare `BARRIER` closes without inserting `trapb`.

For instruction-precision traps with optimization enabled, the pass delays `trapb` while the current shadow satisfies the documented constraints: no destination register is reused, no live-on-entry operand location is overwritten, and no branch/call/label enters the shadow. New trapping instructions begin or extend a shadow when inside exception regions or when requested precision is function/instruction level.

Instruction alignment flows through processor-specific grouping. Each `*_next_group()` starts at an RTL instruction, ignores notes and `USE`/`CLOBBER`, classifies each instruction into issue slots, stops on full slots, unrecognized/complex instructions, branch boundaries, non-insns, or `TImode` boundaries inserted by the scheduler. Unrecognized asm is represented with `len = -1` so the outer loop knows alignment is no longer precise.

`alpha_align_insns_1()` first calls `shorten_branches(get_insns())`, computes a known alignment bounded by `max_align`, then walks groups. Labels resynchronize known alignment via `label_to_alignment()`. Complex asm loses offset knowledge. If a group is larger than the known alignment, the code emits a `gen_realign()` before the group or its label unless this would split a call from its GP reload under explicit relocations. If a group would cross the current aligned block, the code inserts calculated processor-appropriate NOPs before labels/branches/calls or before the current instruction, then advances `ofs` modulo `align`.

`alpha_reorg()` performs late RTL edits. When the current function has exception handlers, it calls `alpha_pad_function_end()` to prevent linker relaxation from deleting GP-load instructions after sibling/noreturn calls. It then inspects the last active instruction; if it is a `PARALLEL` whose first element is unconditional `TRAP_IF`, it emits `gen_unop()` after it so backtraces keep the post-trap PC inside the function.

The file-start and section helpers are direct emitters. The OpenVMS linkage path lazily creates per-function linkage symbols in `cfun->machine->links`, resolves transparent aliases, records whether the reference needs full linkage or code address only, and later writes the `.link`, `.pdesc`, and per-symbol linkage entries.

## State and Data

- Trap-shadow state is local to `alpha_handle_trap_shadows()`: `trap_pending`, `exception_nesting`, and `shadow_summary shadow`. It depends on global `alpha_tp`, `optimize`, and exception region notes in the RTL stream.
- Alignment state in `alpha_align_insns_1()` includes known `align`, current offset `ofs`, previous and current issue-slot masks, group `len`, and `ldgp`, which is initialized from global `alpha_function_needs_gp`.
- Instruction grouping uses bitmask enums `alphaev4_pipe` and `alphaev5_pipe`. EV4 models integer box slots; EV5 models integer and FP slot combinations.
- OpenVMS linkage state is stored in `cfun->machine->links`, a GC-managed `hash_map<nofree_string_hash, alpha_links *>`; each `alpha_links` holds the original function symbol, generated linkage symbol, and relocation kind.
- Target-wide mutable tables touched here include `fixed_regs[]` and `call_used_regs[]` when `TARGET_FPREGS` is false.
- Hook initialization mutates preprocessor target hook macros only at compile time; runtime initialization is the `targetm` object.

## Dependencies

This chunk depends heavily on GCC RTL APIs and target-generated Alpha interfaces: `rtx`, `rtx_insn`, `PATTERN`, `GET_CODE`, `NEXT_INSN`, `next_nonnote_insn`, `prev_nonnote_insn`, `emit_insn_before`, `emit_insn_after`, `gen_trapb`, `gen_realign`, `gen_nop`, `gen_fnop`, `gen_unop`, `recog_memoized`, and generated instruction attributes such as `get_attr_type`, `get_attr_length`, and `get_attr_trap`.

It also depends on GCC assembler and section infrastructure (`asm_out_file`, `default_file_start`, `assemble_name`, `switch_to_section`, `assemble_integer`, section flags, `default_section_type_flags`), target option globals (`TARGET_ABI_OSF`, `TARGET_ABI_OPEN_VMS`, `TARGET_EXPLICIT_RELOCS`, `TARGET_SMALL_DATA`, `TARGET_FPREGS`, `TARGET_LONG_DOUBLE_128`, `alpha_tune`, `alpha_cpu`), and tree-building helpers used by the atomic fenv hook.

The hook table references many functions defined outside this chunk, including address legitimization, scheduling, builtin, calling convention, varargs, trampoline, reload, scalar/vector mode, option override, and print-operand helpers. Their behavior is not visible here but they become part of the same `targetm` integration surface.

## Risks and Edge Cases

- Trap-shadow correctness is safety-critical: an omitted or misplaced `trapb` can break Alpha precise exception semantics. The delayed-shadow optimization relies on conservative RTL summarization from the previous chunk; unsupported RTL forms hit `gcc_unreachable()`.
- The optimized trap-shadow path mutates `shadow` before checking whether the current instruction violates live-on-entry rules. This is intentional for the current bitmask test but is subtle and tied to the assertion around trapping self-dependencies.
- `exception_nesting` is incremented/decremented directly from notes; malformed note pairing would disturb trap insertion.
- Alignment relies on Haifa scheduler `TImode` boundaries and generated instruction attributes. Comments explicitly note imperfect branch scheduling and unscheduled final basic-block instructions, especially for EV5.
- Inline asm loses alignment knowledge through `len = -1`; the implementation assumes asm does not misalign subsequent instructions after resetting known alignment to 4.
- Padding avoids splitting a call from an explicit-reloc GP reload, but similar hazards outside the recognized call/GP pattern would need separate handling.
- The `ldgp` byte countdown prevents padding inside the initial GP-load sequence; if that sequence shape changes outside this chunk, the fixed `8` byte assumption can become stale.
- OpenVMS linkage symbol creation uses function-local numbering and alias following. Wrong alias handling or `rkind` overwrites can affect emitted linkage records for mixed full-linkage and code-address references.
- `alpha_atomic_assign_expand_fenv()` silently returns without setting expressions on non-OSF ABIs; callers must tolerate a target hook that declines expansion.
- Final target hook wiring is broad. A mismatched hook signature or ABI-specific macro condition can affect unrelated compiler phases.

## Unresolved Cross-Chunk References

- The beginning of `summarize_insn()` and the definition of `struct shadow_summary` are immediately before this chunk and are required to fully validate trap-shadow dataflow.
- The pass declarations and gates for `alpha_handle_trap_shadows()` and `alpha_align_insns()` are earlier in the file; they determine when these routines run.
- `alpha_function_needs_gp` is set earlier during function prologue analysis and controls alignment padding around initial GP setup here.
- Many hook targets named in the final macro block are defined in earlier chunks, so this chunk shows registration but not implementation.
- Generated Alpha machine description artifacts provide `TYPE_*`, `TRAP_*`, `UNSPECV_LDGP1`, and the `gen_*` emitters used here.
- The OpenVMS ABI support depends on earlier declarations such as `vms_attribute_table`, `alpha_vms_can_eliminate`, `vms_valid_pointer_mode`, `alpha_procedure_type`, and CUMULATIVE_ARGS layout.
