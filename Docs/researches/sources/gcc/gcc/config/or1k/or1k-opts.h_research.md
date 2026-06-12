# Research: sources/gcc/gcc/config/or1k/or1k-opts.h

## Purpose
This header defines the OpenRISC code-generation model enum used by OR1K option handling.

## Important APIs/data structures
- `enum or1k_cmodel_type` with two values:
  - `CMODEL_SMALL`
  - `CMODEL_LARGE`

## Control flow
There is no executable control flow. Option-parsing and code-generation logic elsewhere include this header to refer to the selected OR1K code model symbolically.

## Dependencies
- Standalone header guarded by `GCC_OR1K_OPTS_H`.
- Intended to pair with OR1K option parsing and machine-description code elsewhere in the target backend.

## Integration points
- Provides the shared enum contract for OR1K `-mcmodel`-style option handling and any code-generation decisions that branch on small versus large code model.

## Risks
- The header only declares the enum; adding more models later requires synchronizing option parsing, defaults, and code-generation consumers elsewhere.
- Because there is no explicit mapping logic here, drift between option values and enum handling must be caught in the implementation files that use it.

## Test/build signals
- Build signal is successful compilation of OR1K option-handling code that includes this header.
- Behavioral signal would come from OR1K option tests ensuring each code model selects the intended relocation/addressing strategy.
