# Research: sources/gcc/gcc/algol68/a68-exports.cc

## Purpose
This file serializes Algol 68 module interface information into a dedicated object-file section so other compilation units can import published modules, modes, operators, priorities, and identifiers.

## Important APIs/data structures
- `MOIF_T` instances are created by `a68_moif_new` and filled with vectors of modes and extracts.
- Extract builders include `a68_add_identifier_to_moif`, `a68_add_indicant_to_moif`, `a68_add_module_to_moif`, `a68_add_prio_to_moif`, and `a68_add_operator_to_moif`.
- Assembly emitters `a68_switch_to_export_section`, `a68_asm_output_mode`, `a68_asm_output_extract`, and `a68_asm_output_moif` define the binary encoding.
- Entry point `a68_do_exports` walks parse trees and emits interfaces for `DEFINING_MODULE_INDICANT` nodes.

## Control flow
- `a68_do_exports` traverses the parse tree recursively, builds a `MOIF_T` per defining module, and derives prelude/postlude symbol names from the mangled module indicant.
- Public revelation parts contribute module extracts; publicized table entries contribute indicants, identifiers, priorities, and operators.
- Mode emission is recursive: referenced submodes are emitted first, labels are memoized in `ASM_LABEL(m)` to break cycles, then the current mode is encoded.
- Final output switches to the export section and emits a binary layout containing magic/version headers, strings, a modes table, and an extracts table.

## Dependencies
- Uses many GCC codegen facilities: sections, dwarf2 asm emitters, `assemble_string`, target macros, and internal label generation.
- Depends on Algol68 frontend structures/macros such as `MOID_T`, `TAG_T`, `TABLE_T`, `PUBLICIZED`, `PACK`, and symbol mangling helpers.

## Integration points
- Produces data read later by `a68-imports.cc` and `a68-imports-archive.cc`.
- The chosen section name and binary format are the contract between exporter and importer.
- Optional `flag_a68_dump_moif` integrates with frontend debugging/dumping.

## Risks
- Export/import format drift is the main risk; any layout change must be mirrored in the importer.
- Recursive mode handling depends on early label installation to avoid infinite recursion.
- The file stores offsets relative to a module label, so section/assembler assumptions matter across object formats.

## Test/build signals
- Build validation requires successful use of GCC section/asm helpers on supported object formats, including Mach-O and AIX variants.
- No dedicated tests are present; integration would be verified by compiling/exporting a module and importing it from another translation unit.
