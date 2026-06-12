# Research: sources/gcc/gcc/config/i386/cet.h

## Purpose
Provides assembler-side support for Intel CET by defining an `ENDBR` macro and emitting the GNU property note that advertises IBT and SHSTK requirements in ELF binaries.

## Important APIs/Data Structures
- `_CET_ENDBR`
- Property bit macros `__PROPERTY_IBT`, `__PROPERTY_SHSTK`, `__PROPERTY_BITS`
- Inline assembly note-section template for `.note.gnu.property`

## Control Flow
The header is only meaningful under `__ASSEMBLER__`. It conditionally defines `_CET_ENDBR` based on `__CET__` and target width, and if building ELF with CET enabled it emits note-section directives at inclusion time.

## Dependencies
Depends on assembler preprocessing, `__CET__`, `__ELF__`, width macros like `__LP64__`, and the consumer assembler/linker understanding GNU property notes.

## Integration Points
This file connects compiler-defined CET macros to assembly output and ELF metadata. It complements `cetintrin.h`, which provides the C intrinsic interface for shadow-stack instructions.

## Risks
Because the note is emitted textually, accidental multiple inclusion in assembly could duplicate notes unless include discipline is correct. Incorrect property bits would misrepresent binary requirements to loaders.

## Test/Build Signals
Good signals include assembly/preprocessing tests verifying `_CET_ENDBR` expansion, note-section presence, and correct IBT/SHSTK property bits in produced ELF notes.
