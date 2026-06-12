# Research: sources/gcc/gcc/config/avr/elf.h

## Purpose
`elf.h` overrides generic ELF defaults for the AVR backend. It is a narrow policy header that adjusts retain-section support, alignment limits, string handling limits, init/fini handling, and function-name declaration behavior.

## Important APIs/Data Structures
- `SUPPORTS_SHF_GNU_RETAIN`: conditionally forced to `1` when host binutils support the retain flag.
- `MAX_OFILE_ALIGNMENT`: capped at `32768 * 8`.
- `STRING_LIMIT`: set to `64`.
- `ASM_DECLARE_FUNCTION_NAME`: redirected to `avr_declare_function_name`.
- `INIT_SECTION_ASM_OP` and `FINI_SECTION_ASM_OP`: undefined to keep crtstuff conservative on AVR.

## Control Flow
- This file contributes compile-time macro overrides when AVR is built in an ELF configuration.
- The retain support override is gated to GCC-host, non-target, non-generator builds.
- Generic GCC assembly emission later consults these macros for object emission and function labeling.

## Dependencies
- Depends on `auto-host.h` for `HAVE_GAS_SHF_GNU_RETAIN`.
- Depends on an AVR-specific function declaration helper named `avr_declare_function_name`.
- Assumes upstream ELF defaults from `elfos.h` or related headers are already in play and need selective correction.

## Integration Points
- Complements [`avr.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avr.h), which also routes function declaration output through AVR-specific code.
- Affects GCC's assembly and crtstuff behavior for AVR ELF targets.
- Its retain support setting matters for recognizing `attribute((retain))` in a backend where crtstuff itself is not used in the usual way.

## Risks
- These are low-level object-format knobs; mistakes can surface as assembler incompatibilities, bad section flags, or subtle startup/runtime issues.
- The comment explicitly notes a workaround for generic `defaults.h` behavior. If generic assumptions change, this header can become stale.
- Alignment and string-limit changes are conservative policy decisions; changing them without backend-wide review could alter object layout or diagnostics.

## Test/Build Signals
- Build signal: correctness is visible in preprocessor-expanded target macros and emitted assembly/object properties, not in standalone execution.
- Useful checks include assembler support for retained sections, function label emission tests, and object/alignment regression tests on AVR ELF builds.
