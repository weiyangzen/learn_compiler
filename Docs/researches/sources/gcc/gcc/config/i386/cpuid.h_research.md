# Research: sources/gcc/gcc/config/i386/cpuid.h

## Purpose
Centralizes symbolic bit definitions for x86 CPUID feature leaves and vendor signatures so GCC runtime detection code can reason about ISA availability and CPU identity without hardcoded literals spread across the tree.

## Important APIs/Data Structures
- Feature-bit macros such as `bit_AVX`, `bit_AVX512VNNI`, `bit_AVXVNNIINT8`, `bit_IBT`
- Vendor signature macros like `signature_INTEL_*`, `signature_AMD_*`, `signature_HYGON_*`
- Coverage for standard, extended, sub-leaf, XSAVE, PT, Keylocker, and AMX-related leaves

## Control Flow
No functions exist. This file is a constant-definition catalog consumed by runtime detection logic elsewhere, especially code that issues CPUID instructions and interprets the returned registers.

## Dependencies
Only depends on preprocessing, but its consumers depend on the macro names staying synchronized with CPUID architectural definitions.

## Integration Points
Used directly by `driver-i386.cc` and likely by other x86 detection code. It forms the low-level vocabulary connecting raw CPUID registers to higher-level feature enums and CPU-name heuristics.

## Risks
Staleness is the main risk: new CPU features require new bit macros, and incorrect bit positions silently mis-detect capabilities. Because the file is shared infrastructure, any mistake propagates widely.

## Test/Build Signals
Validation comes from compile-time availability plus runtime detection tests or unit tests that compare known CPUID register samples against expected macro interpretations.
