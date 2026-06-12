# Research: sources/gcc/gcc/config/csky/csky_isa.def

## Purpose

`csky_isa.def` is the declarative inventory of named ISA feature bits for the C-SKY backend. It defines both primitive features such as `div`, `dsp`, and `fpv3_df` and composed architecture/FPU macros such as `CSKY_ISA_CK803` or `CSKY_ISA_FPv3`. Like other GCC `.def` files, it is intended to be included with different macro bindings so the same feature list can generate enums and composed feature sets consistently.

## Important APIs and Data Structures

The base API is the macro stream:

- `CSKY_ISA(CNAME, DESCRIPTION)` for primitive feature records.

Primitive records cover:

- architecture-extension steps: `E1`, `E2`, `2E3`, `3E3r1`, `3E7`, `7E10`
- special instructions: `div`, `fcr`
- optional instruction families: `dsp`, `java`
- FPU capability bits: `fpv2_sf`, `fpv2_df`, `fpv2_divd`, `fpv3_hi`, `fpv3_hf`, `fpv3_sf`, `fpv3_df`

When `CSKY_ISA_MACRO` is enabled, the file also defines composed macro sets:

- architecture bundles: `CSKY_ISA_CK801`, `CSKY_ISA_CK802`, `CSKY_ISA_CK803`, `CSKY_ISA_CK803R1`, `CSKY_ISA_CK807`, `CSKY_ISA_CK810`, `CSKY_ISA_CK860`
- optional groups: `CSKY_ISA_DSP`
- FPU bundles: `CSKY_ISA_FPv2_SF`, `CSKY_ISA_FPv2`, `CSKY_ISA_FPv2_DIVD`, `CSKY_ISA_FPv3_HF`, `CSKY_ISA_FPv3_HSF`, `CSKY_ISA_FPv3_SDF`, `CSKY_ISA_FPv3`

The data structure is therefore layered: primitive named bits first, then macro compositions that flatten to lists of those bits.

## Control Flow

The file has two phases:

1. Emit primitive feature records through `CSKY_ISA(...)`.
2. Under `#ifdef CSKY_ISA_MACRO`, define composed feature-list macros in terms of `CSKY_ISA_FEATURE_GET(...)`.

Consumers choose which phase matters:

- `csky_isa.h` includes the file with `CSKY_ISA` rebound to build the `enum csky_isa_feature`.
- `csky_cores.def` uses the composed macros to attach inherited feature lists to architectures, cores, and FPUs.
- `csky.cc` later populates runtime feature arrays by iterating over the generated enum values.

There is no executable control flow, but the composition order matters. For example, `CSKY_ISA_CK810` expands to all `CK807` bits plus `7E10`, and `CSKY_ISA_FPv3` expands to both half-float and single/double-float capability bits.

## Dependencies

- The file assumes the includer has defined `CSKY_ISA`.
- The composed-macro section assumes `CSKY_ISA_FEATURE_GET` is available, which is normally provided by `csky_isa.h`.
- `csky_cores.def` depends on the composed macro names staying stable.
- `csky.cc` depends on these feature names matching the boolean array indices used in `csky_arch_isa_features[]`.

## Integration Points

- `csky_isa.h` converts this file into the canonical `enum csky_isa_feature`.
- `csky_cores.def` consumes the composed macros to describe architecture/core/FPU capabilities.
- `csky.h` and `csky.cc` expose the runtime test macro `CSKY_ISA_FEATURE(...)` that ultimately traces back to feature names defined here.
- The machine description and predicates in the rest of the backend rely on these feature bits to decide whether instruction patterns are valid.

## Risks

- Because composed macros expand to raw comma-separated feature lists, a small naming or ordering mistake can silently alter many CPUs’ capabilities.
- The file mixes architectural progression bits with optional instruction-family bits. Misclassifying a feature can produce incorrect defaults for multiple cores.
- The `CK860` composition includes `CSKY_ISA_FEATURE_GET(3E3r1)` in addition to `CK810` inheritance; that looks intentional but is the sort of non-obvious special case that can be lost during refactoring.
- Descriptions are informational only; consumers trust the identifiers, not the prose, so semantic drift can happen if comments are updated without matching feature logic.

## Test/Build Signals

- Successful generation of `enum csky_isa_feature` through `csky_isa.h` is the first build signal.
- Correct option-to-feature behavior in `csky.cc` is a stronger behavioral signal, especially for DSP, divide, Java, and FPU-related code generation.
- Architecture-specific instruction-selection tests across `CK801` through `CK860` help confirm that the composed feature bundles match actual backend expectations.
- Any backend code using `CSKY_ISA_FEATURE(...)` indirectly tests the consistency of this file’s identifiers and compositions.
