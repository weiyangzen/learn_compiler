# Research: sources/gcc/gcc/config/csky/csky_cores.def

## Purpose

`csky_cores.def` is the canonical X-macro inventory for C-SKY architectures, concrete cores, and FPU option names. It does not implement runtime logic directly. Instead, it centralizes the backend’s supported target matrix so multiple consumers can include the file with different `CSKY_ARCH`, `CSKY_CORE`, or `CSKY_FPU` macro definitions and generate synchronized enums, tables, option metadata, and feature bit lists from one source of truth.

## Important APIs and Data Structures

The file exposes three macro-driven data streams:

- `CSKY_ARCH(NAME, CORE, ARCH, ISA)`: architecture families such as `ck801`, `ck802`, `ck803`, `ck807`, `ck810`, and `ck860`. Each entry names a representative core, a base-architecture enum tag, and inherited ISA features.
- `CSKY_CORE(CORE_NAME, INTERNAL_IDENT, TUNE_IDENT, ARCH, ISA)`: concrete CPU variants such as `ck803ef`, `ck803efhtr1`, `ck807f`, `ck810ftv`, and `ck860f`. These entries capture the public option spelling, unique internal identifier, scheduling/tuning identity, base architecture, and additional feature bits beyond the architecture baseline.
- `CSKY_FPU(NAME, CNAME, ISA)`: FPU option names such as `fpv2_sf`, `fpv2`, `fpv2_divd`, `fpv3_hf`, `fpv3_hsf`, `fpv3_sdf`, and `fpv3`.

The data structure is implicit: each macro invocation is a record, and consumers choose how to materialize it. In `csky.cc`, the file is used to build `all_architectures[]`, `all_cores[]`, and `all_fpus[]`. In `csky_genopt.sh`, it is parsed textually to emit `csky_tables.opt`.

## Control Flow

The file has three sequential sections guarded by `#ifdef`:

1. Architecture definitions under `#ifdef CSKY_ARCH`.
2. Core definitions under `#ifdef CSKY_CORE`.
3. FPU definitions under `#ifdef CSKY_FPU`.

Inclusion control flow is therefore entirely determined by the includer:

- A consumer defines exactly the macro family it wants.
- It includes `csky_cores.def`.
- Only the matching section expands, yielding records in a stable source order.

Feature inheritance is encoded declaratively. Architecture entries usually reference composed macros such as `CSKY_ISA_CK803`, while core entries add optional bits like `CSKY_ISA_DSP` or `isa_bit_3E3r1` on top of the architecture default. FPU entries contribute another feature layer that `csky.cc` can OR into the active ISA bitmap when hard-float is enabled.

## Dependencies

- The file assumes the includer has defined one or more of `CSKY_ARCH`, `CSKY_CORE`, or `CSKY_FPU`.
- Its feature lists depend on names from `csky_isa.def`/`csky_isa.h`, especially macros like `CSKY_ISA_CK810`, `CSKY_ISA_DSP`, and `CSKY_ISA_FPv3`.
- Consumers in `csky.cc` expect its internal identifiers to align with generated option enums such as `TARGET_CPU_ck803ef` and `TARGET_FPU_fpv2_sf`.
- `csky_genopt.sh` depends on the textual layout of `CSKY_ARCH`, `CSKY_CORE`, and `CSKY_FPU` lines and parses them with `awk`, so formatting stability matters beyond the C preprocessor.

## Integration Points

- `csky.cc` includes this file multiple times with different macro definitions to build CPU, architecture, and FPU lookup tables.
- `csky_genopt.sh` uses it as the raw source for generating the `EnumValue` blocks in `csky_tables.opt`, which powers option parsing for `-mcpu=`, `-march=`, and `-mfpu=`.
- Generated option enums in `csky_opts.h` rely on the same naming scheme, so public option strings and internal identifiers need to stay aligned.
- Scheduling and cost-model selection depend on the `TUNE_IDENT` field, even when a public CPU name aliases another tuning core.

## Risks

- This file is the single source of truth for supported CPUs, so any typo propagates widely into option parsing, table lookups, and tuning.
- It mixes architectural inheritance with per-core feature deltas. If a new architecture feature is added in the wrong layer, the backend can either under-enable or over-enable instructions for an entire CPU family.
- Textual consumers are fragile. `csky_genopt.sh` assumes a particular macro-call structure and token layout.
- There is a concrete suspicious entry: `CSKY_CORE ("ck810ft",  ck810ff,  ck810ft,  CK810, ...)` uses `ck810ff` as the internal identifier while the public/tuning names are `ck810ft`. If accidental, it can misalign generated CPU enums and table lookups.

## Test/Build Signals

- Build-time signals include successful regeneration and parsing of `csky_tables.opt`, correct emission of `TARGET_CPU_*` and `TARGET_FPU_*` enum references, and successful compilation of `csky.cc` table initializers.
- Option tests for `-mcpu=`, `-march=`, and `-mfpu=` are the most direct behavioral checks because they consume names declared here.
- ISA-feature-sensitive code-generation tests across DSP, R1, and FPU-bearing cores help confirm that architecture inheritance and per-core overrides are correct.
- Any change in entry ordering can affect generated enum values, so stable option tests and backend self-consistency checks are relevant.
