# Research: sources/gcc/gcc/config/aarch64/aarch64-errata.h

## Purpose
This header centralizes GCC driver-spec handling for selected AArch64 Cortex-A53 errata workarounds. It decides when to pass linker-side fix flags through, and when to erase or disable compile-time fix options so that explicit `-mcpu`/`-march` choices outside the intended baseline do not accidentally enable incompatible workarounds.

## Important APIs/Data Structures
Everything is macro-driven. The foundational helpers are `TARGET_SUPPRESS_OPT_SPEC(OPT)` and `TARGET_TURN_OFF_OPT_SPEC(FLAG)`. They feed the public spec fragments `CA53_ERR_835769_SPEC`, `CA53_ERR_843419_SPEC`, `CA53_ERR_835769_COMPILE_SPEC`, `CA53_ERR_843419_COMPILE_SPEC`, `AARCH64_ERRATA_LINK_SPEC`, and `AARCH64_ERRATA_COMPILE_SPEC`.

## Control Flow
Control is encoded in GCC spec strings. For each erratum, the header selects a default-on or default-off behavior based on `TARGET_FIX_ERR_A53_835769_DEFAULT` and `TARGET_FIX_ERR_A53_843419_DEFAULT`. The `%{...}` logic suppresses or negates flags whenever the user explicitly chooses an `-mcpu` or `-march` that fails `%:is_local_not_armv8_base(...)`, thereby limiting these workarounds to the intended base cores/architectures.

## Dependencies
The file depends on GCC driver spec syntax, the `%:is_local_not_armv8_base` spec function, and the two build-time default macros. It does not perform architectural checks itself; it composes spec fragments that the driver later interprets.

## Integration Points
`aarch64-elf-raw.h`, `aarch64-gnu.h`, and `aarch64-freebsd.h` all import the exported `AARCH64_ERRATA_LINK_SPEC` and `AARCH64_ERRATA_COMPILE_SPEC` fragments into their `LINK_SPEC`/`CC1_SPEC` definitions. This header is therefore shared across multiple AArch64 subtargets.

## Risks
Spec-language errors here can be subtle because incorrect option suppression may only appear under certain driver-argument combinations. The logic is also intentionally policy-heavy: changing what counts as “base” architecture can alter whether workarounds are silently injected or stripped.

## Test/Build Signals
The best tests are driver-spec cases that vary `-mcpu`, `-march`, explicit `-mfix-*`, and `-mno-fix-*` flags and inspect the resulting compiler/linker command lines. Build success alone is not enough because the interesting behavior is in option expansion, not compilation.
