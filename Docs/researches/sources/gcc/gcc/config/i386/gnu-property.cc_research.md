# Research: sources/gcc/gcc/config/i386/gnu-property.cc

## Purpose
This source emits `.note.gnu.property` notes for x86 objects, describing control-flow protection and ISA requirements/needs in ELF output. It extends GCC's file-end emission with GNU property notes alongside executable-stack marking.

## Important APIs/data structures
- `emit_gnu_property(unsigned int type, unsigned int data)`
- `file_end_indicate_exec_stack_and_gnu_property()`
- Key state inputs: `ptr_mode`, `flag_cf_protection`, `ix86_needed`, `ix86_has_no_direct_extern_access`

## Control flow
1. `emit_gnu_property` switches to `.note.gnu.property`, aligns the note, and prints the ELF note layout: name length, data length, note type, vendor string `"GNU"`, property type, property payload size, and payload data.
2. `file_end_indicate_exec_stack_and_gnu_property` always calls `file_end_indicate_exec_stack()` first.
3. It returns early if no CET bits, no ISA-needed state, and no indirect-extern-access requirement are present.
4. It builds a `feature_1` bitmask from branch/return CF protection settings and emits `GNU_PROPERTY_X86_FEATURE_1_AND` if needed.
5. It builds an `isa_1` bitmask from target feature predicates, grouping them into baseline/V2/V3/V4 levels, and emits `GNU_PROPERTY_X86_ISA_1_NEEDED` when nonzero.
6. It emits the indirect-extern-access property when required.

## Dependencies
- Depends on GCC backend state from `tm.h`, `output.h`, `linux-common.h`, and `i386-protos.h`.
- Uses section switching and assembly-output helpers such as `switch_to_section`, `get_section`, `ASM_OUTPUT_ALIGN`, and `asm_out_file`.

## Integration points
- Registered as a target file-end hook by some Linux/ELF target headers.
- Consumed by linkers/loaders/tooling that interpret GNU property notes for CET and ISA level requirements.

## Risks
- Property numbers and bit encodings are ABI contracts with the ELF ecosystem.
- The function infers ISA level from many target booleans; mistakes here misdescribe binaries to the loader.
- Assembly note layout is manually printed, so off-by-one or alignment mistakes would corrupt the note.

## Test/build signals
- Good signals are assembly-output tests that inspect `.note.gnu.property` contents under different target flags.
- ELF note inspection in integration tests is especially valuable because the output is manually formatted text.
