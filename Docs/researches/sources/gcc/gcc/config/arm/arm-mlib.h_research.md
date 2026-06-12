# Research: sources/gcc/gcc/config/arm/arm-mlib.h

## Purpose
This header sets the ARM multilib default option list. In this snapshot it forces the default branch-protection multilib dimension to `mbranch-protection=none`.

## Important APIs/data structures
- `MULTILIB_DEFAULTS` macro expands to `{ "mbranch-protection=none" }`.

## Control flow
There is no runtime control flow. The macro is consumed by GCC multilib configuration logic when constructing default library variants and option mappings.

## Dependencies
- Depends on GCC build/config infrastructure that reads `MULTILIB_DEFAULTS`.
- Indirectly tied to ARM branch-protection option parsing and multilib generation rules.

## Integration points
- Participates in target library layout and default multilib selection for ARM.
- Keeps branch-protection options from implicitly creating or selecting a non-default library variant.

## Risks
- Changing the default affects library search paths and ABI/compatibility expectations across toolchain builds.
- Because it is a single macro, its impact is easy to overlook during option-policy changes.

## Test/build signals
- Multilib generation and install-layout tests are the clearest build signals.
- Regressions would surface as wrong default library selection or missing matching multilibs rather than frontend failures.
