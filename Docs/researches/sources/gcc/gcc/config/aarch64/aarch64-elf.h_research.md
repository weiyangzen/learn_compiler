# Research: sources/gcc/gcc/config/aarch64/aarch64-elf.h

## Purpose
This header defines core ELF/assembler conventions for AArch64 targets. It configures label output, section directives, constructor/destructor handling, jump table emission, alignment directives, ABI/endian self-specs, and assembler option forwarding.

## Important APIs/Data Structures
This is a macro configuration header. Notable definitions are `ASM_OUTPUT_LABELREF`, section directive macros like `TEXT_SECTION_ASM_OP` and `CTORS_SECTION_ASM_OP`, `TARGET_ASM_CONSTRUCTOR`, `TARGET_ASM_DESTRUCTOR`, `ASM_OUTPUT_MAX_SKIP_ALIGN`, `ASM_OUTPUT_ADDR_DIFF_ELT`, `DRIVER_SELF_SPECS`, `ASM_SPEC`, and `TYPE_OPERAND_FMT`. It also derives `ENDIAN_SPEC`, `ABI_SPEC`, and `MULTILIB_DEFAULTS` from compile-time target settings.

## Control Flow
The file’s effects are split between compile-time configuration and driver-spec expansion. During assembly emission, macros such as `ASM_OUTPUT_ADDR_DIFF_ELT` branch on `GET_MODE(BODY)` to select `.byte`, `.2byte`, or `.word` table entries. During driver processing, `DRIVER_SELF_SPECS` forces default endianness and ABI options onto the command line when the user does not specify them.

## Dependencies
This header relies on many backend-provided helpers and macros: `aarch64_asm_output_labelref`, `aarch64_elf_asm_constructor`, `aarch64_elf_asm_destructor`, `MCPU_MTUNE_NATIVE_SPECS`, `HAVE_GAS_MAX_SKIP_P2ALIGN`, `TARGET_DATA_MODEL`, and mode/RTL utilities used inside `ASM_OUTPUT_ADDR_DIFF_ELT`.

## Integration Points
It is the central ELF-flavored AArch64 target header, intended to be combined with OS-specific headers such as `aarch64-elf-raw.h`, `aarch64-gnu.h`, or `aarch64-freebsd.h`. Those headers layer driver/linker behavior on top of these core ELF output conventions.

## Risks
Assembler/output macros are difficult to unit test in isolation, and mistakes can corrupt emitted assembly rather than producing clean compile failures. The `TARGET_DATA_MODEL` switch is a hard configuration point; unsupported values intentionally fail the build. The manual jump-table encoding path must remain consistent with AArch64 case-vector lowering.

## Test/Build Signals
Build success validates macro references and target-data-model selection. Stronger signals come from assembler-output tests for constructors/destructors, jump tables, alignment directives, ABI/endian defaults, and `-falign-*` behavior when GAS supports `.p2align`.
