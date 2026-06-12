# Research: sources/gcc/gcc/internal-fn.h

## Purpose
`internal-fn.h` is the public interface for GCC’s internal-function subsystem. It exposes the metadata tables and query helpers that let middle-end passes recognize, classify, and reason about `IFN_*` calls without depending on individual lowering implementations. It also defines small enums used as encoded operands for specialized internal functions such as `IFN_UNIQUE`, `IFN_GOACC_LOOP`, and `IFN_GOACC_REDUCTION`.

## Important APIs/Data Structures
- `enum ifn_unique_kind`, `enum ifn_goacc_loop_kind`, and `enum ifn_goacc_reduction_kind` define constant encodings for operand 0 of several special internal functions. These enums are part of the protocol between GIMPLE producers and the later expanders/lowerers.
- `internal_fn_name_array`, `internal_fn_flags_array`, and `internal_fn_fnspec_array` are exported metadata tables. Inline wrappers `internal_fn_name`, `internal_fn_flags`, and `internal_fn_fnspec` provide indexed access.
- `struct direct_internal_fn_info` is the central classification record for direct-optab internal functions. `type0` and `type1` describe which return/argument types determine optab mode selection, while `vectorizable` marks pointwise operations that can be lifted to vector forms.
- Direct-function query APIs:
  - `direct_internal_fn_p`
  - `vectorizable_internal_fn_p`
  - `direct_internal_fn`
  - `direct_internal_fn_types`
  - `direct_internal_fn_supported_p`
  - `direct_internal_fn_optab`
- Higher-level semantic queries:
  - commutativity/associativity and widening helpers
  - conditional/length mapping helpers such as `get_conditional_internal_fn`, `get_len_internal_fn`, `conditional_internal_fn_code`, `get_unconditional_internal_fn`
  - memory-shape helpers such as `internal_load_fn_p`, `internal_store_fn_p`, `internal_gather_scatter_fn_p`, and argument-index queries for mask/len/else/stored-value/offset/scale/alias-pointer
- `MASK_LOAD_ELSE_ZERO`, `MASK_LOAD_ELSE_M1`, and `MASK_LOAD_ELSE_UNDEFINED` define canonical sentinel values used when probing supported masked-load “else” semantics.

## Control Flow
- This header itself contains almost no runtime control flow beyond trivial inline table lookups and wrappers around overloaded support functions.
- Normal usage flow is:
  - a pass identifies a `gcall` as an internal function
  - it queries metadata such as flags, directness, vectorizability, or conditional pairing
  - if the function is optab-backed, it derives type pairs and asks whether the target supports the operation
  - for memory-style IFNs it requests canonical operand positions through `internal_fn_*_index` helpers rather than hardcoding argument numbers
- The encoded enums influence control flow later in `internal-fn.cc` expanders, especially for `IFN_UNIQUE` and OpenACC-related operations.

## Dependencies
- Includes `insn-codes.h` and `insn-opinit.h`, so the header depends on generated backend instruction and optab declarations.
- Uses GCC core types such as `tree`, `tree_pair`, `gcall`, `internal_fn`, `optimization_type`, `code_helper`, and `vec<int>`, which must already be visible in includers.
- Relies on tables and implementations defined in `internal-fn.cc`.

## Integration Points
- Middle-end optimization passes use these declarations to manipulate internal calls in a target-aware way without reaching into backend expansion details.
- Vectorization, if-conversion, OpenMP/OpenACC lowering, sanitizer passes, and memory-operation canonicalization all depend on the operand-index and conditional-mapping helpers.
- The backend-facing support checks bridge GIMPLE-level abstract operations to `optab` and `insn_code` availability.

## Risks
- The interface is compact but contract-heavy. If `internal-fn.cc` changes entry ordering, table sizing, or argument conventions without corresponding header updates, callers can misclassify operations.
- Argument-index helpers centralize many ad hoc calling conventions. New internal functions that resemble existing masked/conditional/gather forms but are not added to these switches can be silently mishandled by analysis passes.
- `direct_internal_fn_info` uses compact bitfields and sentinel values `-1`/`-2`; misuse or misunderstanding of these conventions can break optab type selection.
- The encoded enums are operand ABI, not just documentation. Reordering values would break any producer/consumer that serializes or pattern-matches the integer constants.

## Test/Build Signals
- Compilation catches missing declarations or type mismatches quickly because many passes include this header.
- Semantic validation is more diffuse: correct argument indices, conditional mappings, and support predicates are exercised indirectly by vectorization, masking, OpenACC/OpenMP, and sanitizer test coverage rather than by this header alone.
- The strong inline/table-based design means most regressions manifest as incorrect later decisions rather than linker errors.
