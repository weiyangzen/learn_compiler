# Chunk Research: chunk_497a23094d88_0001

Source path: `sources/gcc/gcc/target.def`
Line range: 1-5701

## Scope

This chunk is the first 5,701 lines of GCC's target hook definition file. It is not ordinary executable C++ code; it is macro-driven declaration input consumed by files that define `DEFHOOK`, `DEFHOOKPOD`, `DEFHOOK_UNDOC`, `HOOK_VECTOR`, and related macros. The chunk starts with the target hook file preamble and the include of `target-hooks-macros.h`, then defines the root `gcc_target` initializer and several nested hook vectors. The requested range ends in the documentation string for `TARGET_RETURN_POPS_ARGS`, before that hook's visible signature/default and before the `TARGET_CALLS` vector is closed.

## APIs and Hook Groups

- Lines 22-33 establish the macro contract and begin the root target hook vector: includers must provide the hook-generation macros, `HOOK_TYPE` is set to `"Target Hook"`, and `HOOK_VECTOR (TARGET_INITIALIZER, gcc_target)` starts the top-level target structure.
- Lines 31-929 define the `TARGET_ASM_OUT` / `asm_out` hook vector. Visible hooks cover assembler expression syntax, integer emission, CFI/unwind and exception labels, symbol visibility, function prologue/epilogue text emission, sections and relocations, constructor/destructor emission, C++ MI thunk emission, file/LTO boundaries, command-line switch recording, section anchors, debug filename output, constant address printing, operand printing, and assembler-name mangling.
- Lines 935-1620 define the `TARGET_SCHED` / `sched` vector. Hooks expose scheduler costs, priorities, issue rates, ready-list reordering, macro fusion, DFA cycle state, multipass scheduling callbacks, costly-dependence decisions, speculation support, scheduler context save/restore, dispatch scheduling, exposed-pipeline state, reassociation width, and scheduling-fusion priorities.
- Lines 1625-1653 define `TARGET_SIMD_CLONE` hooks for OpenMP SIMD clone vector sizes, target attributes, and clone usability.
- Lines 1658-1665 define the `TARGET_SIMT` vector with a visible hook for SIMT thread-group vectorization factor.
- Lines 1670-1680 define the `TARGET_OMP` vector with OpenMP device trait matching for kind/arch/ISA.
- Lines 1685-1783 define the `TARGET_GOACC` vector. Hooks validate OpenACC launch dimensions, report dimension limits, lower fork/join and reduction operations, adjust or expand accelerator-private variables, create worker broadcast records, and lay out shared memory.
- Lines 1788-2116 define the `TARGET_VECTORIZE` vector. Hooks provide vector builtin lookup, vectorization costs, preferred vector alignments and modes, vector permutation support, misalignment support, reduction splitting, alternate autovectorization modes, vector mask modes, masked-operation cost policy, gather/scatter preferences and builtins, and vector cost-model allocation.
- Lines 2121-3443 return to top-level `TARGET_` hooks for conditional internal-function defaults, instruction selection, offload symbol recording, absolute alignment, option updates, libgcc modes, attribute merging and compatibility, bit-field layout, endian queries, scalar/fixed/decimal floating support, builtins, function multiversioning, mangling, libfuncs/libc/libm policy, jump modification, conditional compare support, constants, TLS, address legitimacy, section anchors, IFUNC support, sibling calls, current-function context, symbol binding, profiling, section info encoding, shift/truncation behavior, setjmp behavior, pointer modes, errno aliasing, mode bit-transfer capability, and red-zone asm clobbers.
- Lines 3445-3589 define `TARGET_ADDR_SPACE_HOOKS` for named address spaces: pointer and address modes, valid pointer modes, address legitimacy and legalization, subset relationships, whether address zero is valid, RTL conversion between spaces, DWARF encoding, diagnostics, and alternate address spaces for compiler-generated read-only data.
- Lines 3594-4890 continue top-level hooks for local alignment lowering, static and constant alignment, mode-attribute translation, scalar/vector mode support, vector ABI compatibility and alignment, array modes, libgcc floating-mode support, `_FloatN` support, register and memory move costs, callee-save and frame allocation costs, by-pieces memory operation policy, unaligned access cost, optab availability, small register classes, flags register number, RTL and address costs, instruction and if-conversion costs, poly-int estimates, delay-slot speculation policy, initial-value allocation, UNSPEC trap analysis, DWARF register/CFI support, fixed condition-code registers, late prologue/epilogue policy, target reorg, `va_list` and PCH hooks, short enums, setjmp frame values, inline asm adjustment, stack protector support, stack scrubbing support, speculation-safe value support, low-overhead loop hooks, combined-insn validation, DLL import validation, constant anchors, memory model checking, and AddressSanitizer shadow policy.
- Lines 4891-5701 start `TARGET_CALLS` / `calls`, whose members have no special macro prefix. Visible call hooks cover promotion, struct returns, pass-by-reference, varargs setup, call argument staging, argument naming, stack/register passing policy, argument advancement and padding, function return locations, libcall results, ABI descriptors, stack-boundary and DRAP handling, zeroing call-used registers, debug stack slots for arguments, static chains, trampolines, custom nested-function descriptors, and the opening documentation for callee/caller argument popping.

## Control Flow

The source's control flow is expansion-time rather than runtime flow. `HOOK_VECTOR` opens a logical struct/vector scope, individual `DEFHOOK*` entries add typed fields with documentation and defaults, `HOOK_VECTOR_END` closes complete vectors, and `#undef`/`#define HOOK_PREFIX` changes the generated hook names between groups. The visible sequence is linear and declarative; any real runtime dispatch happens later through generated `targetm` fields and backend overrides, not inside this file.

Within the declared APIs, there are important behavioral call sequences:

- Assembler output hooks are invoked by assembly emission paths around object emission, function boundaries, section switches, labels, unwind metadata, symbol visibility, file start/end, and operand printing.
- Scheduler hooks are invoked by Haifa/DFA scheduling before, during, and after scheduling regions and cycles; several callbacks are paired (`init`/`finish`, `init_global`/`finish_global`, context allocation/init/set/clear/free, multipass begin/issue/backtrack/end/init/fini).
- OpenACC/OpenMP/SIMD/SIMT hooks participate in front-end and middle-end lowering decisions before RTL expansion.
- Vectorization hooks feed cost and legality decisions in the tree vectorizer and decide whether vector builtins, masks, gathers/scatters, permutations, misaligned operations, and alternate vector modes are available.
- Address and constant hooks are queried by RTL expansion, reload/LRA, CSE, section selection, and address validation. Several hooks distinguish strict reload-time addressing from non-strict pre-reload addressing.
- Calls hooks form an ABI protocol: argument promotion and classification feed `TARGET_FUNCTION_ARG`, `TARGET_FUNCTION_ARG_ADVANCE` updates cumulative state, call setup hooks bracket argument emission, return-value hooks define caller/callee result locations, and trampoline/static-chain hooks support nested functions.

## State

This chunk defines hook metadata and default initializers rather than local mutable variables. The state it exposes is target state stored in generated target hook structures, especially:

- The top-level `gcc_target` structure and nested structs such as `asm_out`, `sched`, `simd_clone`, `simt`, `omp`, `goacc`, `vectorize`, `addr_space`, and `calls`.
- Hook defaults, including function defaults such as `default_assemble_integer`, `default_function_section`, `default_vectorize_create_costs`, `default_legitimate_address_p`, `default_function_arg`, and many `hook_*` no-op/constant helpers.
- POD default values such as assembler directive strings, `TARGET_ASM_UNWIND_EMIT_BEFORE_INSN` defaulting true, `.GCC.command.line`, `.rodata`, `absolute_biggest_alignment`, `libfunc_gnu_prefix`, anchor offsets, `flags_regnum`, low-overhead-loop costs, and `custom_function_descriptors`.
- Implicit compiler-global state referenced by hook documentation, including `flag_pic`, `regs_ever_live`, `frame_pointer_needed`, `current_function_is_leaf`, `crtl->args.pops_args`, `cfun`, reload state, target flags, section flags, register classes, `Pmode`, `ptr_mode`, `word_mode`, and machine modes.

The file itself relies on macro expansion state through `HOOK_PREFIX`. That prefix changes from `TARGET_ASM_` to `TARGET_`, then to group-specific prefixes such as `TARGET_SCHED_`, `TARGET_VECTORIZE_`, `TARGET_ADDR_SPACE_`, and no special prefix for `TARGET_CALLS`. Mis-scoping a prefix would generate or initialize the wrong hook names.

## Dependencies

- `target-hooks-macros.h` is included at line 24 and defines or supports the macro language used here.
- Includers of `target.def` must provide the expansion macros. The same file can be included multiple times to generate declarations, initializers, documentation, or other hook tables.
- Type dependencies visible in signatures include GCC core IR and backend types: `tree`, `const_tree`, `rtx`, `const_rtx`, `rtx_insn`, `rtx_call_insn`, `machine_mode`, `scalar_mode`, `scalar_int_mode`, `scalar_float_mode`, `opt_machine_mode`, `section`, `function`, `gimple_stmt_iterator`, `gcall`, `edge`, `HARD_REG_SET`, `addr_space_t`, `cumulative_args_t`, `function_arg_info`, `predefined_function_abi`, `poly_int64`, `poly_uint64`, `wide_int`/`widest_int`, and DWARF CFI types.
- Default implementations and helper defaults are external to this file, mostly named `default_*` or `hook_*`. The chunk references these extensively but does not define them.
- Documentation strings reference many GCC subsystems that consume hooks: `varasm.cc`, `haifa-sched.cc`, `optabs.cc`, `tree-switch-conversion.cc`, `gimple-crc-optimization.cc`, `gimplify.cc`, DWARF/unwind generation, OpenMP/OpenACC lowering, vectorizers, reload/LRA, CSE, register allocation, PCH, libgcc, sanitizer lowering, and call expansion.
- Many hooks preserve compatibility with older target macros or machine-description patterns, such as `GLOBAL_ASM_OP`, `ASM_GENERATE_INTERNAL_LABEL`, `PRINT_OPERAND`, `PRINT_OPERAND_ADDRESS`, `PROMOTE_MODE`, `FUNCTION_VALUE`, `LIBCALL_VALUE`, `FUNCTION_VALUE_REGNO_P`, `STATIC_CHAIN_REGNUM`, `PUSH_ROUNDING`, `REG_PARM_STACK_SPACE`, `TRAMPOLINE_SIZE`, `CLEAR_CACHE_INSN`, `STRICT_ALIGNMENT`, `SHIFT_COUNT_TRUNCATED`, and named RTL patterns.

## Risks and Edge Cases

- This file is a macro DSL. Syntax errors, argument ordering mistakes, or unbalanced `HOOK_VECTOR` scopes can break all generated target hook declarations and initializers, often far from the edited line.
- The line range ends mid-definition for `TARGET_RETURN_POPS_ARGS`; a chunk-level consumer must not assume the hook is complete from this report alone.
- Documentation and signatures are tightly coupled. In several places comments mention legacy macros or document old interfaces; changing hook signatures without updating generated documentation would create backend migration risk.
- Many defaults are permissive no-ops or conservative fallbacks. A backend that fails to override required hooks may silently get poor code generation, ABI-incompatible calls, missing unwind metadata, disabled vectorization, or unavailable sanitizer/runtime support.
- Call ABI hooks are especially sensitive: inconsistent answers between promotion, `function_arg`, `function_incoming_arg`, return-value hooks, varargs hooks, stack alignment hooks, and `return_pops_args` can create caller/callee ABI mismatches.
- Scheduler hooks often form paired lifecycle protocols. Backends that allocate target scheduler context in `init`, multipass hooks, or context hooks must also release or restore it consistently.
- Address-legitimacy hooks distinguish strict and non-strict variants. Accepting pseudo-registers or symbolic addresses in the wrong phase can cause reload/LRA failures or invalid assembly output.
- Vector and mode hooks influence both type layout and optimization legality. Returning true for modes or vector operations that are only partially supported can expose invalid RTL patterns later in expansion.
- POD defaults such as `custom_function_descriptors`, `flags_regnum`, section prefixes, and low-overhead-loop costs encode sentinel meanings. Misinterpreting these values can alter ABI, generated debug info, optimization heuristics, or nested-function security properties.
- Some hooks allow target-specific diagnostics or user-visible warnings. Defaults that suppress diagnostics may be correct for generic targets but inadequate for targets whose features depend on command-line options.

## Unresolved Cross-Chunk References

- The `TARGET_CALLS` vector starts at line 4893 and is still open at line 5701. Its remaining hooks, `HOOK_VECTOR_END (calls)`, and subsequent top-level vectors or hooks are outside this chunk.
- `return_pops_args` begins at line 5665, but the requested range ends inside its documentation string at line 5701. Its type, parameter list, default implementation, and closing macro syntax are outside the visible range.
- All default functions and helper hooks referenced here, such as `default_*`, `hook_*`, `targhook_*`, and `std_*`, are declarations by reference only from this chunk's perspective.
- The macro definitions in `target-hooks-macros.h` and the includers that expand `target.def` are outside this chunk, so the exact generated C++ declarations and initializer syntax must be resolved during per-file merge or surrounding-file research.
- Backend overrides that define target-specific behavior are not present in this file. This chunk only defines the hook surface and defaults, not any architecture-specific implementation.
