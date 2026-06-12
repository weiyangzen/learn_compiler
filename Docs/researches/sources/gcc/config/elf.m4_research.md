# Research: sources/gcc/config/elf.m4

## Purpose
`elf.m4` answers a narrow question: whether the configured target should be treated as an ELF target, especially for LTO-plugin decisions.

## Important APIs/data structures
The file defines `ACX_ELF_TARGET_IFELSE([if-elf], [if-not-elf])`. Its key variable is `target_elf`.

## Control flow
The macro requires `AC_CANONICAL_TARGET`, then matches the target triple against a blacklist of known non-ELF formats such as Darwin, AIX, PE, COFF, VMS, HP-UX, and some specialized bare-metal targets. Anything not matched defaults to `target_elf=yes`. It then runs the caller-supplied shell branch.

## Dependencies
It depends only on canonical target naming and standard Autoconf control macros.

## Integration points
Other configure logic can branch on ELF-ness when deciding whether LTO plugins, linker options, or binary-format-specific features are meaningful.

## Risks
This is a tuple-based heuristic, not a real object-format probe. New targets or unusual hybrids can be misclassified until the blacklist is updated.

## Test/build signals
Signals are downstream configure branches taking the ELF or non-ELF action expected for the target and correctly enabling or disabling ELF-dependent features.
