# Research: sources/gcc/gcc/objc/objc-next-metadata-tags.h

## Purpose
`objc-next-metadata-tags.h` defines the attribute-tag vocabulary used to mark NeXT/Darwin Objective-C metadata with stable identifiers that survive LTO and allow later backend logic to place each metadata object into the correct runtime-specific section.

## Important APIs/data structures
- `enum objc_runtime_tree_index` enumerates all metadata tag slots, including:
  - base/runtime identity tags
  - class/metaclass/category/protocol markers
  - method, ivar, protocol-list, selector-reference, class-reference, module, info, constant-string, property, and ivar-ref tags
- `objc_rt_trees[OCTI_RT_META_MAX]`: global storage for the tag identifiers.
- A large set of macros maps semantic names such as `meta_class`, `meta_sel_refs`, `meta_protocol_extension`, `meta_modules`, `meta_const_str`, and `meta_ivar_ref` onto indexed entries in `objc_rt_trees`.
- `OBJCMETA(DECL,VERS,KIND)`: convenience macro that attaches an attribute list `(VERS, KIND)` to a declaration when a version tag is provided.

## Control flow
This header is declarative. The flow it supports is:
- runtime initialization code interns identifier tags into `objc_rt_trees`;
- metadata-emission code wraps declarations with `OBJCMETA(...)`;
- later compilation/LTO/backend phases can inspect attributes to recognize Objective-C metadata class and intended section placement.

## Dependencies
- Uses GCC `tree` nodes and GTY-managed global arrays.
- Depends on includers to initialize `objc_rt_trees` before using the macro aliases.

## Integration points
- Included directly by `objc-next-runtime-abi-01.cc`, which populates these identifiers and attaches them to emitted metadata declarations.
- Provides the runtime/tagging half of the section-placement scheme described in the NeXT ABI implementation.

## Risks
- The tag system is stringly and positionally defined; producer/consumer disagreement on indices or tag meanings would break metadata placement silently.
- Macro aliases hide that everything shares a single global array, so initialization order matters.
- The `OBJCMETA` macro mutates `DECL_ATTRIBUTES` directly, which can overwrite expectations if callers do not compose attributes carefully.

## Test/build signals
- No tests are present here.
- Build signal depends on successful compilation of the NeXT runtime emitter and any backend code that consumes these attributes.
- Functional validation would require confirming tagged metadata survives LTO and lands in runtime-expected sections.
