# Research: sources/gcc/gcc/config/i386/i386-builtins.h

## Purpose

This header defines the public contract for x86 builtin support inside GCC. It declares the builtin ID space, the metadata structures used to describe ISA-gated builtins, the generated builtin-description arrays, and the backend entry points that other x86 backend code and generic GCC subsystems call.

## Important APIs and Data Structures

- `enum ix86_builtins`: master numeric namespace for all x86 machine-description builtins, including manually listed special cases and all generated entries from `i386-builtin.def`.
- `struct builtin_isa`: stores ISA flag masks, builtin name, type code, const/pure properties, and whether the builtin has been deferred instead of materialized.
- `struct builtin_description`: compact descriptor used by generated `bdesc_*` arrays, containing ISA masks, insn code, user-visible name, builtin code, comparison opcode, and an overloaded `flag` field that often carries function type IDs.
- Generated `bdesc_*` arrays: emitted by macro expansion over `i386-builtin.def`; these provide the registration catalog consumed by `i386-builtins.cc`.
- `ix86_builtins_isa`: external table shared with the implementation for deferred-registration and visibility checks.
- Declared entry points: `ix86_init_builtins`, `ix86_builtin_decl`, `ix86_builtin_vectorized_function`, `ix86_vectorize_builtin_gather`, `ix86_builtin_reciprocal`, `get_builtin_code_for_version`, `fold_builtin_cpu`, and `get_ix86_builtin`.

## Control Flow

This file itself does not execute logic, but it defines the structures that shape later control flow in `i386-builtins.cc`. Registration loops iterate over `bdesc_*` arrays defined here, builtin lookup APIs index through `enum ix86_builtins`, and deferred materialization paths persist state in `ix86_builtins_isa`. The macro-expansion scheme also enforces a strict ordering contract: non-generated builtins come first, then generated blocks must appear in ascending array order so code can use direct array indexing and synthetic first/last markers.

## Dependencies

- `i386-builtin-types.inc`: generated type and function-signature enumerations referenced throughout this header.
- `i386-builtin.def`: generated builtin catalog expanded multiple times to create enum members and `bdesc_*` arrays.
- GCC target/backend enums and typedefs such as `HOST_WIDE_INT`, `enum insn_code`, `enum rtx_code`, and `tree`.
- Consumers in `i386-builtins.cc` and other x86 backend paths that rely on the enum layout and metadata records declared here.

## Integration Points

- `i386-builtins.cc` includes this header as its authoritative enum/descriptor source.
- GCC vectorizer and function multiversioning paths call the declared hooks through the signatures exposed here.
- Any x86 backend file that needs a builtin decl or builtin code can include this header and use `enum ix86_builtins` or `get_ix86_builtin`.
- Generated tables from `i386-builtin.def` form the shared seam between machine-description-maintained builtin inventories and the registration logic.

## Risks

- The enum ordering requirement is fragile: adding a builtin in the wrong region can break direct indexing assumptions in implementation code.
- `struct builtin_description.flag` is polymorphic rather than type-safe, so misuse between function-type IDs and other meanings would be easy to introduce.
- The macro-generated table pattern spreads correctness across multiple files and expansions; local edits can appear harmless while breaking generated aliases or range markers.
- The header exposes large amounts of generated state, so stale generated files or mismatched regeneration can cause subtle compile failures.

## Test/Build Signals

- The header should compile cleanly only when generated includes are in sync; missing or stale generated files are an immediate build signal.
- `BDESC_VERIFY` assertions in the implementation indirectly validate the enum and `bdesc_*` ranges declared here.
- Backend tests covering intrinsic lookup, ISA gating, vectorizer builtin selection, and CPU builtin folding all depend on the declarations staying aligned with the implementation.
