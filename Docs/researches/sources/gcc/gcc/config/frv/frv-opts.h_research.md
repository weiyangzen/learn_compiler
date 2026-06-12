# Research: sources/gcc/gcc/config/frv/frv-opts.h

## Purpose
Defines the FR-V CPU enumeration used by option handling and machine descriptions to identify the selected core variant.

## Important APIs/Data Structures
- `typedef enum frv_cpu { ... } frv_cpu_t` with variants:
  `FRV_CPU_GENERIC`, `FRV_CPU_FR550`, `FRV_CPU_FR500`, `FRV_CPU_FR450`,
  `FRV_CPU_FR405`, `FRV_CPU_FR400`, `FRV_CPU_FR300`, `FRV_CPU_SIMPLE`, `FRV_CPU_TOMCAT`.

## Control Flow
No executable control flow exists. Option parsing and backend conditionals use the enum values to select codegen behavior.

## Dependencies
- The comment states the enum must exactly match the CPU enumeration in `frv.md`.

## Integration Points
- Shared contract between command-line option handling and machine-description logic.
- Likely referenced by backend scheduling, feature gating, and cost selection.

## Risks
- Enum order is semantically important because it must match `frv.md`; reordering or insertion without synchronized updates would break option decoding.

## Test/Build Signals
- Build signal is successful FR-V backend compilation with matching enum references.
- Useful checks include `-mcpu=` option tests that exercise all enum cases.
