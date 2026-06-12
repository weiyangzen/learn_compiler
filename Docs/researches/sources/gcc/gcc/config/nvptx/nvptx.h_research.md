# Research: sources/gcc/gcc/config/nvptx/nvptx.h

## Purpose
This header defines the NVPTX target-machine contract for GCC: driver specs, ABI/layout constants, register model, stack conventions, assembler formatting hooks, and the `machine_function` per-function state shape consumed by `nvptx.cc`.

## Important APIs/data structures
- Driver and preprocessor integration macros: `OPTION_DEFAULT_SPECS`, `ASM_SPEC`, `STARTFILE_SPEC`, `TARGET_CPU_CPP_BUILTINS`, and `GOMP_SELF_SPECS`.
- Storage/type layout macros define endianness, word size, alignments, type widths, pointer mode, and stack-save behavior (`UNITS_PER_WORD`, `PARM_BOUNDARY`, `STACK_BOUNDARY`, `LONG_TYPE_SIZE`, `POINTER_SIZE`, `Pmode`, `STACK_SAVEAREA_MODE`).
- PTX ISA capability predicates `TARGET_PTX_4_0` through `TARGET_PTX_7_8` gate emission features based on `ptx_version_option`.
- The register model is intentionally minimal: `FIRST_PSEUDO_REGISTER`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `enum reg_class`, and helper macros define a virtual target with only a few hard registers reserved for backend bookkeeping.
- Hard-register numbering macros such as `NVPTX_RETURN_REGNUM`, `STACK_POINTER_REGNUM`, `FRAME_POINTER_REGNUM`, `ARG_POINTER_REGNUM`, `STATIC_CHAIN_REGNUM`, `SOFTSTACK_SLOT_REGNUM`, and `SOFTSTACK_PREV_REGNUM` define the symbolic roles that `nvptx.cc` uses during PTX emission.
- `struct nvptx_args` is the cumulative argument state for ABI lowering.
- `struct machine_function` stores per-function backend state: pending call arguments, variadic/static-chain flags, soft-stack/SIMT requirements, return mode, axis predicates/dimensions, broadcast and reduction partition registers, uniform-SIMT registers, and OpenMP SIMD stack sizing.
- Assembler/output macros near the bottom declare how GCC should emit function/object names, alignment, skips, ASCII, alias defs, comments, and debugging labels for PTX text.

## Control flow
This header is consumed at GCC target-configuration time. Preprocessor macros here shape default driver behavior, data layout, and backend hook defaults before `nvptx.cc` installs its runtime hook implementations.

During compilation, the argument and stack macros determine how GCC interprets function ABI state, while the backend allocates and updates `machine_function` instances per function. PTX version feature macros are queried by emission code to allow or deny features like aliases or alloca support.

When GCC emits assembler, the formatting macros here route declaration and low-level textual emission into PTX-compatible forms, with the detailed bodies implemented in `nvptx.cc`.

## Dependencies
- Includes `config/nvptx/nvptx-opts.h` for target option declarations and `nvptx-gen.h` for generated instruction/target details.
- Assumes GCC core types and macros such as machine modes, `HOST_WIDE_INT`, `tree`, `rtx`, and GTY support are already available from surrounding target-header inclusion order.

## Integration points
- `nvptx.cc` depends on the hard-register numbers and `machine_function` layout defined here.
- GCC driver/spec handling uses the `OPTION_DEFAULT_SPECS`, `ASM_SPEC`, and `STARTFILE_SPEC` macros directly.
- The compiler middle-end relies on data-layout macros for ABI/type decisions, while asm emission and target hooks consume the register names, calling-convention macros, and PTX feature predicates.

## Risks
- Many definitions are tightly coupled to `nvptx.cc`; changing register numbers, stack semantics, or `machine_function` fields without matching emitter changes would break generated PTX.
- The register-class model is intentionally degenerate. That is practical for a virtual target, but it also means generic GCC subsystems that expect richer classes can regress if they start relying on unsupported distinctions.
- Feature gating via `TARGET_PTX_*` depends on `ptx_version_option` being correctly validated earlier; if option override changes, these macros may permit invalid PTX constructs.

## Test/build signals
- There are no standalone tests in the header. Validation relies on successful GCC target build integration and target-specific tests covering ABI lowering, asm output, and offload behavior.
- The header includes several deliberate “unsupported” defaults, such as fatal profiling and no sibling-call support elsewhere, which signal expected gaps rather than accidental omissions.
