## `sources/llvm-project/clang/include/clang/Basic/DiagnosticSemaKinds.td`

Partial TableGen view of Clang Sema diagnostics. This chunk defines diagnostic IDs, severities, warning groups, categories, substitutions, and SFINAE/deferral behavior for a large span of semantic analysis: overload resolution, templates, declarations/redeclarations, type checking, ARC/Objective-C, inline asm, CUDA/HIP, atomics, casts, lambdas, and C/C++ compatibility diagnostics.

Purpose: provide declarative diagnostic metadata consumed by Clang’s diagnostic TableGen pipeline. Each `def` names a diagnostic symbol used by Sema implementation code, maps it to an `Error`, `Warning`, `ExtWarn`, `Extension`, `Note`, or `TextSubstitution`, and configures emission behavior via traits like `InGroup`, `DefaultError`, `DefaultIgnore`, `SFINAEFailure`, `NoSFINAE`, `DefaultFatal`, `Deferrable`, `ShowInSystemHeader`, `AccessControl`, and `CategoryName`.

Important symbols and configuration:
- Overload diagnostics are grouped under `let Deferrable = 1`, including `err_ovl_no_viable_function_in_call`, `err_ovl_ambiguous_call`, `err_ovl_deleted_call`, and many `note_ovl_candidate_*` notes. These use `select_ovl_candidate_kind` as a reusable `TextSubstitution`.
- Template diagnostics cover parameter shadowing, non-type template parameter validity, argument arity/kind, specialization, partial specialization, instantiation backtraces, explicit instantiation, dependent lookup, parameter packs, fold expressions, and concepts/constraints.
- Declaration and type diagnostics include redefinition, linkage mismatch, ABI tag handling, tentative definitions, tag mismatches, enum limits, flexible arrays, counted/sized bounds attributes, incomplete/sizeless types, bit-fields, and initializer validation.
- ARC and Objective-C diagnostics use nested `CategoryName` blocks such as `"ARC Semantic Issue"`, `"ARC Weak References"`, `"ARC Restrictions"`, `"ARC Retain Cycle"`, `"ARC and @properties"`, and `"ARC Casting Rules"`.
- Expression/type-check diagnostics cover pointer arithmetic, casts, conditional expressions, assignments/conversions, lvalue/modifiability checks, calls, atomics, CUDA/HIP target restrictions, varargs, unused values, RTTI, `new`/`delete`, exceptions, lambdas, `operator->`, and pseudo-destructors.
- Inline assembly diagnostics live under `"Inline Assembly Issue"` and validate constraints, operands, register names/sizes, duplicate operand names, clobber conflicts, and asm labels.
- ABI/binary-tooling-relevant diagnostics appear around `abi_tag`, Microsoft ABI tag mismatch warnings, calling convention casts, bit-field packing under MS ABI, aligned allocation availability, RTTI-disabled behavior, and CUDA/NVPTX/HIP restrictions.

Dependencies are TableGen diagnostic classes and groups defined elsewhere, such as `Error`, `Warning`, `ExtWarn`, `Extension`, `Note`, `InGroup`, `DiagGroup`, and named warning groups like `CXX20`, `MicrosoftTemplate`, `DeprecatedDeclarations`, `PointerArith`, `ObjCPropertyImpl`, `NonPODVarargs`, and many others. The chunk also depends on enum-formatting hooks such as `%enum_select<...>` and diagnostic formatting operators like `%select`, `%plural`, `%diff`, `%ordinal`, `%sub`, `%q`, and Objective-C-specific `%objcclass` / `%objcinstance`.

Integration role: this file is the semantic diagnostic contract between Clang Sema implementation and generated diagnostic IDs. Sema code emits these symbols; TableGen generates the backing enum/table data used by diagnostics, warning group controls, default severity mapping, category labeling, and message formatting.

Risks:
- Format-string parameter indexes are brittle. Changing `%0`, `%select`, `%diff`, or enum-select layouts requires matching all Sema emission sites.
- Reusing `.Summary` ties diagnostics together; editing one message can unintentionally alter another warning/error.
- Warning group/default severity changes affect command-line compatibility and test expectations.
- `SFINAEFailure`, `NoSFINAE`, `Deferrable`, and `DefaultFatal` alter semantic behavior, not just wording.
- ABI and target-specific diagnostics should be changed cautiously because they document observable cross-target behavior and compatibility modes.

Study notes: read these definitions alongside the Sema call sites that emit `diag::...` IDs. Pay special attention to reusable substitutions (`select_ovl_candidate_kind`, `select_arith_conv_kind`, `subst_int_range`) and warning groups, because they explain how one diagnostic template serves many semantic contexts. This chunk is mostly declarative, but it encodes user-facing compiler behavior and compatibility policy.
