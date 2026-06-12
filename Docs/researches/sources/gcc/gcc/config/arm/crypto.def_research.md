# Research: sources/gcc/gcc/config/arm/crypto.def

## Purpose
This file is a compact declarative table of ARM cryptographic builtins. Like the NEON and VFP builtin definition files, it exists to drive code generation elsewhere rather than to execute logic itself.

## Important APIs/data structures
- Macro families `CRYPTO1`, `CRYPTO2`, and `CRYPTO3`.
- Builtin entries for AES (`aesd`, `aese`, `aesimc`, `aesmc`), SHA1/SHA256 (`sha1h`, `sha1su*`, `sha256h*`, `sha256su*`), and polynomial multiply (`vmullp64`).
- Types include vector unsigned byte and unsigned word modes such as `v16uqi` and `v4usi`, plus scalar integer types like `udi` and `uti`.

## Control flow
There is no runtime control flow. Inclusion-time macro expansion maps each row into generated declarations, enums, or metadata tables in ARM backend code.

## Dependencies
- Depends on the includer defining `CRYPTO1`/`CRYPTO2`/`CRYPTO3`.
- Assumes ARM backend type naming conventions and crypto feature support in consuming code.

## Integration points
- Supplies the backend’s authoritative per-intrinsic crypto builtin inventory.
- Likely consumed alongside other ARM builtin definition files to build one coherent builtin registry and lowering pipeline.

## Risks
- Small files like this can be easy to overlook when new crypto instructions are added to the backend.
- Type mismatches or wrong arity macros would compile into incorrect builtin metadata rather than failing locally here.
- Availability gating must stay aligned with target feature detection outside this file.

## Test/build signals
- Backend compile success verifies macro compatibility.
- Crypto intrinsic tests are needed to validate declaration, typing, and codegen for AES/SHA/PMULL operations.
- Generated table diffs or builtin count changes are useful review signals when entries are added or reordered.
