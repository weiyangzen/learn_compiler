# Research: sources/gcc/gcc/config/sparc/sol2.h

## Purpose
This header specializes the generic Solaris support for the SPARC backend, defining Solaris/SPARC default target flags, assembler CPU mappings, preprocessor CPU macros, option defaults, native CPU detection hookup, TLS/object emission quirks, and Solaris-specific assembler behaviors.

## Important APIs/Data Structures
- Default target/ABI macros `TARGET_DEFAULT`, `SPARC_DEFAULT_CMODEL`, `SPARC_LONG_DOUBLE_TYPE_SIZE`, and `GGC_QUIRE_SIZE`.
- CPU and arch spec machinery: `CPP_CPU_SPEC`, `CPP_CPU_DEFAULT_SPEC`, `CPP_ARCH_SPEC`, `ASM_CPU_SPEC`, `ASM_CPU32_DEFAULT_SPEC`, `ASM_CPU64_DEFAULT_SPEC`, and `OPTION_DEFAULT_SPECS`.
- Driver hooks `EXTRA_SPEC_FUNCTIONS`, `DRIVER_SELF_SPECS`, `CC1_SPEC`, `REGISTER_TARGET_PRAGMAS`, and `ASAN_REJECT_SPEC`.
- Solaris/SPARC output hooks such as `ASM_DECLARE_OBJECT_NAME`, `ASM_OUTPUT_CALL`, `ASM_OUTPUT_ALIGN_WITH_NOP`, `TARGET_ASM_NAMED_SECTION`, and `SECTION_NAME_FORMAT`.

## Control Flow
The header first establishes Solaris/SPARC default flags and code model. It then composes CPU-dependent assembler and preprocessor specs, including architecture spellings that differ across V9, UltraSPARC, Niagara, and M8 families. Driver expansion uses those specs plus `driver-sparc.cc` to implement `-mcpu=native`, injects pointer-size and stack-bias policy through `CC1_SPEC`, and registers Solaris pragmas from the shared Solaris layer. During emission, SPARC-specific Solaris hooks adjust `.skip`, TLS object typing, `.init/.fini` call sequences, named section syntax, and NOP-filled alignment.

## Dependencies
It depends on the generic Solaris layer from `config/sol2.h`, the SPARC base backend, Solaris assembler/linker capabilities, and the shared pragma support declared in `sol2-protos.h`. It also expects `sparc_solaris_elf_asm_named_section` and host CPU detection support to exist elsewhere.

## Integration Points
This file is the architecture-specific Solaris overlay that sits between the generic Solaris policy and the SPARC backend. It is where SPARC CPU names, assembler spellings, TLS section rules, and ABI quirks are reconciled with Solaris toolchain expectations.

## Risks
This header is one of the densest policy files in the set: it mixes CPU mapping, ABI defaults, assembler syntax variants, TLS object typing, and Solaris compatibility workarounds. Incorrect edits can break only certain CPUs, only Sun `as`, only GNU `as`, or only one ABI mode, making regressions difficult to localize.

## Test/Build Signals
Strong signals include Solaris/SPARC driver tests for CPU and ABI option expansion, preprocessor macro tests, assembler syntax checks under Sun `as` and GNU `as`, TLS object emission tests, and link/runtime tests for Solaris startup and long-double compatibility paths.
