# Research: sources/gcc/gcc/common/config/i386/cpuinfo.h

## Purpose
This header implements x86 runtime CPU detection for GCC's builtin CPU queries and function multiversioning support. It identifies vendor, family/model/subtype, and a large set of ISA features by querying CPUID and OS-managed extended state.

## Important APIs/Data Structures
Key data structures are `__processor_model`, `__processor_model2`, and the implicit second feature array used for features beyond the first 32 bits. Important helper APIs are `has_cpu_feature`, `set_cpu_feature`, `reset_cpu_feature`, `get_amd_cpu`, `get_hygon_cpu`, `get_intel_cpu`, `get_zhaoxin_cpu`, `get_available_features`, and `cpu_indicator_init`. The file also defines many XCR and XSAVE-related constants used to decide whether AVX, AVX-512, AMX, and APX are actually usable.

## Control Flow
The flow begins in `cpu_indicator_init`: if CPUID is unavailable or incomplete, vendor falls back to `VENDOR_OTHER`. Otherwise it reads CPUID leaf 0 and 1, records max levels, calls `get_available_features` to harvest feature bits across standard and extended leaves, then classifies the CPU by vendor-specific family/model logic. `get_available_features` is the central detection engine: it checks OSXSAVE and XCR state first, then conditionally enables features only when the OS supports the required state components, and finally derives higher-level bundles like `x86-64-v2/v3/v4`. Vendor classifiers refine type/subtype names and occasionally clear features to model known quirks, as with Zhaoxin.

## Dependencies
The file depends on CPUID intrinsics/macros, backend feature enums from `i386-cpuinfo.h`, and optional test macros `CHECK___builtin_cpu_is` / `CHECK___builtin_cpu_supports` that appear designed for self-checking builds. It also assumes exact alignment with GCC's builtin feature naming.

## Integration Points
This header underpins runtime dispatch for x86 multiversioning and builtin CPU queries. It is the bridge between raw processor identification and the symbolic feature names exposed elsewhere in GCC.

## Risks
This is a compatibility-critical file. Risks include stale family/model tables, incorrect OSXSAVE gating that marks features usable when they are not, and enum drift against the rest of GCC's x86 builtin machinery. Because it detects emerging features like AMX, AVX10, APX, and vendor-specific subtypes, maintenance lag is especially dangerous.

## Test/Build Signals
Strong signals come from x86 builtin CPU tests, multiversion dispatch tests, and self-check configurations that use the `CHECK___builtin_cpu_*` hooks. Failures would often show up as wrong runtime dispatch rather than compile-time errors.
