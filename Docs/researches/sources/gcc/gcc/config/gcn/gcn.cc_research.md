# Research: sources/gcc/gcc/config/gcn/gcn.cc

## Purpose

`sources/gcc/gcc/config/gcn/gcn.cc` is the central target implementation file for GCC's AMD GCN backend. It binds GCC's generic target hook interface to GCN-specific behavior and fills in the target policy that is too large or stateful to express in machine descriptions alone. The file covers:

- target option initialization and architecture selection
- kernel attribute parsing and HSA ABI setup
- register-class, mode, and constant legality rules
- address-space validation and legalization for flat/global/LDS/GDS/scratch memory
- calling convention, stack frame, prologue/epilogue, trampolines, and libfunc setup
- builtin declaration and expansion
- vectorization policy and vector permutation/reduction helpers
- late machine-dependent reorganization for EXEC handling and manual wait-state insertion
- OpenACC/OpenMP offload integration
- assembler metadata, symbol/section selection, and operand printing

The file ends by wiring these pieces into `targetm` through a large `TARGET_*` override table, making it effectively the backend's policy hub.

## Important APIs and data structures

### Global target state

- `enum gcn_isa gcn_isa`: selected ISA variant, derived from command-line architecture selection.
- `const struct gcn_device_def gcn_devices[]`: device capability table populated from `gcn-devices.def`; drives ISA choice, XNACK/SRAM-ECC defaults, wavefront behavior, and metadata emission.
- LDS reservation state:
  - `acc_lds_size`
  - `gang_private_hwm`
  - `hash_map<tree, int> lds_allocs`
  These coordinate gang-private/shared-memory placement and metadata sizing.
- floating-point immediate state:
  - `dconst4`
  - `dconst1over2pi`
  - `ext_gcn_constants_init`
  Used to recognize hardware-inline FP literals.

### Per-function state

- `machine_function` is allocated by `gcn_init_machine_status()` and then populated throughout the file.
- Important `machine_function` fields inferred from use:
  - `use_flat_addressing`
  - `normal_function`
  - `args` (`gcn_kernel_args`)
  - `kernarg_segment_alignment`
  - `kernarg_segment_byte_size`
  - `need_frame_pointer`
  - `outgoing_args_size`
  - `pretend_size`
  - `local_vars`
  - `lr_needs_saving`
  - `callee_saves`
  - `reduction_base`
  - `reduction_limit`

This object is the backend's main carrier for ABI decisions, frame layout, and kernel-launch state.

### Kernel argument model

- `gcn_kernel_arg_types[]`: declarative table of HSA kernel entry arguments, including metadata pseudo-directives, modes, and whether register numbers are fixed or dynamically allocated.
- `default_requested_args`: default kernel inputs expected by the ABI.
- `struct gcn_kernel_args` is populated by `gcn_parse_amdgpu_hsa_kernel_attribute()` and copied into `cfun->machine->args`.

This model connects source-level `__attribute__((amdgpu_hsa_kernel(...)))` strings to SGPR/VGPR allocation, metadata emission, register fixing, and prologue behavior.

### Builtin model

- `enum gcn_builtin_type_index`
- `struct gcn_builtin_description`
- `gcn_builtins[]` populated from `gcn-builtins.def`
- `gcn_builtin_types[]`
- `gcn_builtin_decls[]`

This subsystem describes target builtins declaratively, then maps them to either direct instruction expansion (`B_INSN`), overload handling, or error paths.

### Hook entry points with high leverage

Some of the most important exported hooks and helpers are:

- `gcn_option_override`
- `gcn_handle_amdgpu_hsa_kernel_attribute`
- `gcn_hard_regno_mode_ok`
- `gcn_addr_space_legitimate_address_p`
- `gcn_addr_space_legitimize_address`
- `gcn_secondary_reload`
- `gcn_function_arg` / `gcn_function_arg_advance`
- `gcn_init_cumulative_args`
- `gcn_expand_prologue` / `gcn_expand_epilogue`
- `gcn_init_builtins` / `gcn_expand_builtin`
- `gcn_vectorize_vec_perm_const`
- `gcn_md_reorg`
- `gcn_goacc_validate_dims`
- `gcn_hsa_declare_function_name`
- `print_operand` / `print_operand_address`

## Control flow

### 1. Compiler startup and target option normalization

Compilation enters the backend through `gcn_option_override()`. This function:

- installs `gcn_init_machine_status()` as the machine-function allocator
- forces PIE/PIC because the HSA runtime ignores ELF load addresses
- resolves the active device and ISA from `gcn_arch`
- sizes LDS reservations for OpenACC/OpenMP and gang-private use
- validates XNACK/SRAM-ECC combinations against device capabilities
- derives target defaults from the selected device table

This stage establishes global policy used later by ABI logic, code generation, and metadata emission.

### 2. Attribute parsing and kernel ABI shaping

When the front end sees `amdgpu_hsa_kernel`, `gcn_handle_amdgpu_hsa_kernel_attribute()` validates the function/type attachment and delegates to `gcn_parse_amdgpu_hsa_kernel_attribute()`. That parser:

- starts from `default_requested_args`
- validates each string specifier
- rejects duplicates and unknown names
- enforces implied requests such as `work_item_id_z => work_item_id_y => work_item_id_x`
- allocates dynamic SGPR slots for requested runtime values
- counts SGPR usage and errors if it exceeds the ABI limit

Later, `gcn_init_cumulative_args()` consults those attributes again to decide whether a function is a normal callee or an HSA kernel entry point, populates `cfun->machine->args`, and emits a warning if OpenMP unified shared memory is requested while XNACK is disabled.

### 3. Register and mode policy

The register/mode section defines the legal storage model the rest of the backend depends on:

- scalar and vector mode support (`gcn_scalar_mode_supported_p`, `VnMODE`, `gcn_vector_mode_supported_p`)
- register-count calculations (`gcn_class_max_nregs`, `gcn_hard_regno_nregs`)
- hard-register legality and alignment constraints (`gcn_hard_regno_mode_ok`)
- register classes (`gcn_regno_reg_class`, `gcn_spill_class`, `gcn_ira_change_pseudo_allocno_class`)
- mode reinterpretation limits (`gcn_can_change_mode_class`, `gcn_modes_tieable_p`, `gcn_truly_noop_truncation`)

The key control-flow property here is that later emitters assume these invariants are true. For example, vector DImode/TImode placement, aligned multi-register pairing, and special handling for EXEC/VCC/aperture registers all originate in this section.

### 4. Immediate and vector helper layer

The constant-recognition helpers (`gcn_inline_fp_constant_p`, `gcn_fp_constant_p`, `gcn_inline_constant_p`, `gcn_constant_p`, `gcn_constant64_p`) gate whether patterns may use inline literals, immediate operands, or must materialize values in registers.

Utility helpers then build common RTL structures:

- `gcn_operand_part` / `gcn_operand_doublepart`
- `gcn_vec_constant`
- `gcn_gen_undef`
- macro-generated vector pattern dispatchers such as `gen_movvNm`, `gen_addvNm3`, `gen_gathervNm_expr`

These form a reusable layer above the machine description, especially for vector/scalar lane-mask-aware expansion.

### 5. Address-space validation and legalization

The address subsystem is one of the file's most important control-flow branches. It classifies addresses differently for:

- scalar flat
- scratch
- flat / flat scratch
- global
- LDS / GDS

`gcn_addr_space_legitimate_address_p()` checks canonical RTL forms for each space. `gcn_addr_space_legitimize_address()` then normalizes cases GCC may build in noncanonical form, especially vector LDS/GDS accesses and vectorized scalar addresses.

Additional helpers such as:

- `gcn_expand_scalar_to_vector_address`
- `gcn_expand_scaled_offsets`
- `gcn_valid_move_p`
- `gcn_secondary_reload`

bridge legality rules into actual instruction formation. This is where backend policy turns into whether a load/store can be emitted directly, requires SGPR/VGPR staging, or must go through a secondary reload.

### 6. ABI and frame management

The ABI path splits between normal functions and HSA kernels.

For normal functions:

- `gcn_function_arg` and `gcn_function_arg_advance` allocate scalar and vector argument registers with alignment-aware packing.
- `gcn_compute_frame_offsets()` derives frame sizes, caller/callee-save requirements, and LR/frame-pointer handling.
- `move_callee_saved_registers()` serializes scalar saves through VGPR lanes and spills VGPR/AVGPR state through vector scatter/gather sequences.
- `gcn_expand_prologue()` and `gcn_expand_epilogue()` implement upward-growing stack adjustments, frame-pointer setup, DWARF notes, and return-register uses.

For kernels:

- `gcn_init_cumulative_args()` marks entry points from attributes, `main`, or OpenMP target entrypoint attributes.
- `gcn_expand_prologue()` synthesizes wave offsets, stack pointers, flat scratch setup, packed work-item unpacking, and optional OpenMP runtime entry calls.
- `gcn_expand_epilogue()` optionally emits OpenMP exit calls or writes a scalar return value through a kernarg-provided pointer for test/runtime compatibility.

This split is central to the file: almost every ABI-sensitive hook checks `cfun->machine->normal_function`.

### 7. Builtins and libfuncs

`gcn_init_libfuncs()` fills missing optab/libcall mappings, especially for:

- `TImode` scalar arithmetic helpers
- packed div/mod helpers for vector integer modes

`gcn_init_builtins()` builds target-specific builtin declarations and overrides selected generic OpenACC builtins with GCN-specific pointer types.

`gcn_expand_builtin()` dispatches through `gcn_builtins[]` to:

- direct pattern emission for arithmetic/vector builtins
- custom atomic compare-and-swap expansion
- OpenMP/OpenACC dimension queries
- barriers and single-thread coordination builtins
- stack/kernarg/dispatch pointer queries
- thread-local "first call" tracking through spare queue-pointer bits

The expansion layer is a mix of thin wrappers over machine patterns and custom RTL sequences where ABI state or address-space handling matters.

### 8. Vectorization policy

The vectorization section defines how GCC should perceive GCN SIMD:

- masks are `DImode` EXEC-style bitmasks
- all supported vector modes are explicitly enumerated
- preferred vector width biases toward 32 lanes on wave64-compatible RDNA parts, otherwise 64
- gather/scatter is preferred
- misaligned vector accesses are generally allowed except for packed-structure cases
- vector permutation is implemented through `ds_bpermute` plus EXEC-mask merging
- scalar reductions are expanded through DPP shuffle trees when available

This section is policy-heavy rather than ABI-heavy: it teaches GCC's vectorizer what transformations map cleanly to GCN.

### 9. Late machine-dependent reorganization

`gcn_md_reorg()` is the main late pass and one of the highest-risk areas in the file. It performs two distinct jobs:

1. EXEC-state repair
- scans basic blocks
- infers implicit EXEC requirements from instruction attributes and VGPR/AVGPR usage
- inserts EXEC writes before instructions that require lane masks
- preserves explicit EXEC semantics by saving/restoring prior values when needed
- restores EXEC at block exits if it remains live

2. Manual wait-state insertion
- tracks a sliding window of recent instructions, their unit/type/reads/writes, and age
- models undocumented or under-documented hardware hazards not handled automatically
- inserts `gen_nops(...)` when required for SALU/VALU/VMEM/VCC/EXEC/AVGPR dependencies
- branches behavior by target families such as CDNA1 and CDNA3

This pass is where backend correctness depends on microarchitectural details rather than only on RTL legality.

### 10. Offload/runtime and assembler emission

OpenACC/OpenMP helpers validate launch dimensions, expose gang/worker/vector sizes and positions, decide fork/join behavior, and compute shared-memory layout. These hooks integrate kernel codegen with libgomp/liboffload expectations.

Assembler output then serializes backend state into:

- `.amdgcn_target` directives
- `.amdhsa_kernel` properties
- embedded AMDGPU metadata YAML
- section selection for LDS objects and fake exception tables
- operand/address printing rules for the assembler's operand syntax
- DWARF register numbering and register spans

The assembler path is where internal register allocation and ABI choices become object-file-visible contract.

## Dependencies

### GCC internal dependencies

The file depends broadly on GCC backend infrastructure:

- RTL construction and transformation: `rtl.h`, `emit-rtl.h`, `recog.h`, `print-rtl.h`, `rtl-iter.h`
- target hook interfaces: `target.h`, `target-def.h`
- machine and ABI support: `backend.h`, `calls.h`, `expr.h`, `explow.h`, `cfgrtl.h`
- mode and register analysis: `regs.h`, `df.h`, `insn-attr.h`, `optabs.h`
- front-end bridge types: `tree.h`, `gimple.h`, `cgraph.h`, `builtins.h`, `langhooks.h`
- diagnostics and options: `diagnostic-core.h`, `opts.h`
- OpenMP/OpenACC support: `omp-general.h`
- DWARF/unwind support: `dwarf2.h`

### GCN-specific dependencies

- `gcn-devices.def`: device capability table
- `gcn-builtins.def`: builtin catalog
- `gt-gcn.h`: GTY-generated GC support
- the machine description and generated `gen_*` expanders referenced throughout

Many helpers here assume the existence of machine-description patterns with exact names and operand orders. The file is therefore tightly coupled to the `config/gcn` `.md` files and generated insn metadata.

### Runtime/toolchain dependencies

The file embeds assumptions about:

- HSA/HSACO metadata formats
- libgomp/OpenACC/OpenMP runtime entry/exit conventions
- `mkoffload` parsing of emitted assembler comments
- assembler acceptance of AMDGPU directives and operand syntax
- helper library symbols such as `__divti3`, `__udivmoddi4`, vector div/mod libcalls

## Integration points

### GCC target hook table

The `TARGET_*` override block at the end is the clearest integration map. `gcn.cc` provides implementations for:

- address spaces
- ABI hooks
- register allocation policy
- builtin setup and expansion
- vectorization policy
- machine-dependent reorg
- OpenACC/OpenMP hooks
- assembly and debug emission

This makes the file the glue between GCC generic passes and GCN-specific semantics.

### Machine descriptions

The macro-generated vector helper wrappers and builtin expanders call large numbers of generated `gen_*` functions. That means:

- this file depends on precise instruction pattern naming
- machine-description attributes like `type`, `exec`, `unit`, `flatmemaccess`, `laneselect`, `vcmp`, `transop`, and `vccwait` feed directly into reorg and hazard logic
- print hooks must match the operand formatting expected by those patterns

### Offload toolchain

Kernel entry handling integrates with:

- front-end attributes
- GCC OpenMP/OpenACC lowering
- libgomp runtime helpers (`gomp_gcn_enter_kernel`, `gomp_gcn_exit_kernel`)
- host-generated kernarg/stack setup
- `mkoffload` via `OPENACC-DIMS` assembler comments

### Debug/unwind and object metadata

Frame notes in prologue/epilogue code, `gcn_debug_unwind_info()`, `gcn_dwarf_register_number()`, and `gcn_dwarf_register_span()` integrate this backend with GCC's DWARF generation pipeline. The HSA metadata emitter integrates with assemblers/loaders expecting `.amdhsa_*` and `.amdgpu_metadata` directives.

## Risks

### EXEC-state correctness

`gcn_md_reorg()` mutates EXEC around instructions based on both explicit uses and inferred implicit requirements. Any mismatch between:

- insn attributes
- actual hardware semantics
- liveness analysis
- explicit EXEC users

can silently miscompile masked vector code, especially around calls, partial EXEC definitions, and basic-block boundaries.

### Microarchitectural hazard modeling

The manual NOP insertion logic encodes many family-specific hazard rules, including comments that some are empirically observed or not fully documented. This creates several maintenance risks:

- new ISA families may require additional rules
- attribute changes can invalidate hazard predicates
- optimistic age modeling assumes all instructions cost one wait slot, which is acknowledged as approximate

### Address-space and pointer assumptions

The backend contains explicit assumptions such as:

- LDS-to-flat conversion via aperture high bits
- normal functions forcing flat addressing only when pointer arguments are visible
- default address-space resolution falling back to `DEFAULT_ADDR_SPACE`

These heuristics may be correct for offload-dominant flows but can become brittle if broader pointer provenance or new address-space semantics are introduced.

### ABI bifurcation between kernels and normal functions

Large portions of the file branch on `normal_function`. Bugs in classification or drift between the two paths can affect:

- register fixing
- stack setup
- return-value handling
- metadata emission
- runtime helper insertion

The special handling of `main()` and OpenMP target entrypoints as kernels is convenient for tests but is another implicit convention to preserve.

### LDS layout and cross-CU behavior

`gcn_print_lds_decl()` explicitly notes that gang-private LDS layout is handled locally and may allow clobbering across compilation units because the linker is not relied upon for layout. That is a documented architectural risk, not just a code smell.

### Builtin coverage and partial implementations

Builtin expansion mixes mature cases with placeholders and commented-out functionality. Some paths contain `FIXME`, unsupported modes, or `sorry`/`gcc_unreachable()` behavior, so adding new builtins or changing types can expose incomplete coverage quickly.

### Debug/unwind fidelity

Kernel prologue/epilogue code contains notional DWARF adjustments and comments about debugger limitations. Unwind correctness is likely more fragile for kernels, packed work-item handling, and nonstandard stack setup than for ordinary scalar CPU backends.

## Test/build signals

### In-source signals that the file is test-sensitive

- `gcn_option_override()` leaves one vectorization-related parameter at its default because "the testsuites expects it".
- `gcn_init_cumulative_args()` treats `main()` as a kernel specifically so the testsuite can run.
- `gcn_expand_epilogue()` writes a scalar return value in a way described as compatible with `gcn-run`, which is a strong signal that runtime tests depend on this path.
- `gcn_goacc_validate_dims()` warns and rewrites user-visible launch dimensions, so OpenACC tests likely assert both diagnostics and normalized behavior.

### Build/runtime contract signals

- `output_file_start()` and `gcn_hsa_declare_function_name()` emit target and HSA metadata directives; successful assembly depends on exact directive syntax.
- `gcn_asm_init_sections()` works around assembler section-flag failures by redirecting exception data to a fake section, so assembler compatibility is an active concern.
- `gcn_init_libfuncs()` registers many required helper symbols; link-time failures would occur if the runtime/compiler-rt side does not provide them.
- `gcn_fixup_accel_lto_options()` indicates LTO/offload option inheritance can affect correctness and may need targeted build coverage.
- OpenMP unified shared memory emits warnings when XNACK is disabled, which is a useful expected diagnostic signal in builds that exercise offload requirements.

### Practical validation areas implied by the code

High-value regression coverage for this file should exercise:

- kernel attribute parsing and SGPR/VGPR assignment
- normal-function versus kernel prologue/epilogue generation
- address-space legality for flat/global/LDS/GDS/scalar-flat
- builtin expansion for atomics, barrier, dimension queries, and stack helpers
- vector permutation and reduction generation
- EXEC repair across explicit EXEC uses and calls
- CDNA/RDNA hazard cases that require inserted NOPs
- assembler metadata emission and LDS symbol placement

No project-wide build or test execution was performed for this report; the signals above are inferred from the source's control flow, diagnostics, comments, and hook wiring.
