# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-enumitem.h

## Purpose
This header defines the inline lowering logic for individual enum variants from AST into HIR.

## Important APIs/Data Structures
`ASTLoweringEnumItem::translate` is the single public entry point and returns `HIR::EnumItem*`. The class overrides visitors for plain variants, tuple variants, struct variants, and discriminant-bearing variants. It builds `HIR::EnumItem`, `HIR::EnumItemTuple`, `HIR::EnumItemStruct`, and `HIR::EnumItemDiscriminant` objects while allocating `Analysis::NodeMapping` entries for both variants and nested fields.

## Control Flow
Variant lowering is visitor driven. Each visitor allocates mappings, rejects explicit visibility on enum variants with a diagnostic, lowers child field types or discriminant expressions, and constructs the matching HIR node. `translate` then registers the variant’s def-id and source location in `Analysis::Mappings`.

## Dependencies
The header includes the general lowering umbrella, type and expression lowerers, diagnostics, and HIR forward declarations.

## Integration Points
`ASTLoweringItem::visit(AST::Enum&)` delegates each non-stripped variant to this class and later registers each resulting HIR enum item against the parent enum.

## Risks
Duplicate struct-field names rely on the shared `struct_field_name_exists` helper and currently break out of processing on duplicates rather than continuing recovery. The visibility error path means semantic validation is interleaved with lowering.

## Test/Build Signals
Enum tests with tuple fields, struct fields, explicit discriminants, stripped variants, and invalid per-variant visibility exercise this file. Def-id and location registration are also important for downstream diagnostics.
