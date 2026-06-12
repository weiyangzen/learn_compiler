# Research: sources/gcc/gcc/config/rs6000/amo.h

## Purpose
This header exposes Power ISA 3.0 atomic memory operation intrinsics for 64-bit Power targets. It wraps the `lwat`, `ldat`, `stwat`, and `stdat` instruction families in inline C functions generated from macro templates.

## Important APIs/Data Structures
- Compile guards require both `_ARCH_PWR9` and `_ARCH_PPC64`.
- `enum _AMO_LD` and `enum _AMO_ST` name the sub-opcodes for load-atomic and store-atomic operations.
- Macro templates `_AMO_LD_SIMPLE`, `_AMO_LD_CMPSWP`, `_AMO_LD_INCREMENT`, `_AMO_LD_DECREMENT`, `_AMO_ST_SIMPLE`, and `_AMO_ST_TWIN` generate the public inline API.
- Generated functions include operations such as `amo_lwat_add`, `amo_lwat_cas_neq`, `amo_ldat_swap`, `amo_stwat_twin`, and signed variants for 32-bit and 64-bit element types.

## Control Flow
The file uses macro expansion rather than runtime branching to define the API surface. Each generated inline function emits a specific `asm volatile` sequence with constrained registers and memory operands. Compare-and-swap helpers reserve consecutive registers through named register variables (`r8`, `r9`, `r10`), and increment/decrement helpers deliberately reference adjacent memory words to match instruction semantics.

## Dependencies
- `<stdint.h>` for fixed-width integer types.
- Compiler support for Power inline assembly constraints, including `+Q`, `=r`, and named register variables.
- Power ISA 3.0 backend/assembler support for `lwat`, `ldat`, `stwat`, and `stdat`.

## Integration Points
This is an installed intrinsic header meant for user code or runtime libraries targeting POWER9-class 64-bit systems. It integrates directly with the assembler and depends on the RS/6000 toolchain accepting these mnemonics and operand encodings.

## Risks
- The operations require aligned memory and exact addressing forms; misuse compiles easily but can fault or misbehave at runtime.
- The explicit register usage in compare-and-swap helpers can increase register pressure and may interact with surrounding inline assembly.
- The implementation deliberately uses `asm volatile` and memory operands with side effects, so optimizer and portability assumptions must remain conservative.

## Test/Build Signals
Expected signals are compile-time rejection when HTM prerequisites are missing, successful assembly on POWER9/ppc64 targets, and instruction-level tests confirming that fetch-modify-return and twin-store helpers emit the intended opcodes and preserve semantics.
