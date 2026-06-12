# Research: sources/gcc/gcc/config/rs6000/linuxaltivec.h

## Purpose
This small header forces an AltiVec-enabled default configuration for GNU/Linux PowerPC targets. It is essentially a preset overlay for toolchains intended to default to VMX/AltiVec support and the corresponding ABI.

## Important APIs/data structures
- Redefines `TARGET_DEFAULT` to include `OPTION_MASK_ALTIVEC`, preserving `MASK_LITTLE_ENDIAN` when necessary.
- Sets `ASM_DEFAULT_EXTRA` so assembler invocations gain `-maltivec` unless the user explicitly disables AltiVec or enables VSX.
- Sets `SUBSUBTARGET_OVERRIDE_OPTIONS` to assign `rs6000_altivec_abi = 1`.

## Control flow
The only branch is on compile-time endianness in `TARGET_DEFAULT`. After inclusion, GCC's normal option-processing flow sees AltiVec as a default target capability, and backend option override processing turns on the AltiVec ABI.

## Dependencies
- Depends on rs6000 option masks and the global `rs6000_altivec_abi` variable.
- Assumes surrounding target headers provide the standard assembler spec framework that consumes `ASM_DEFAULT_EXTRA`.

## Integration points
- Used as an overlay on top of rs6000/Linux target configuration.
- Influences frontend predefined capability behavior indirectly through the enabled AltiVec backend state.
- Affects assembler command lines and ABI-sensitive vector parameter handling.

## Risks
- Default-enabling AltiVec changes ABI and code generation expectations; using this header in the wrong multilib/toolchain context could create binaries incompatible with older CPUs.
- The automatic assembler flag injection can hide misconfiguration until runtime on unsupported hardware.

## Test/build signals
- Validate with option-default tests ensuring AltiVec is on by default and disabled only via explicit user flags.
- ABI-sensitive vector argument/return tests are the most relevant functional signal.
- Endianness-specific config tests should confirm `TARGET_DEFAULT` preserves little-endian bits.
