# Research: sources/gcc/gcc/config/rs6000/htmintrin.h

## Purpose
This header defines the low-level RS/6000 Hardware Transactional Memory status and metadata interface. It does not start or end transactions itself; instead it exposes typed aliases and bit-extraction macros for decoding HTM state, especially TEXASR/TEXASRU failure information.

## Important APIs/Data Structures
- Compile-time guard `#ifndef __HTM__` rejects inclusion unless the HTM instruction set is enabled.
- Type aliases `texasr_t`, `texasru_t`, `texasrl_t`, `tfiar_t`, and `tfhar_t` define the architectural register-value types used by HTM helper APIs.
- `_HTM_STATE(CR0)` plus `_HTM_NONTRANSACTIONAL`, `_HTM_SUSPENDED`, and `_HTM_TRANSACTIONAL` decode the transaction state returned in condition-register bits.
- `_TEXASR_EXTRACT_BITS` and `_TEXASRU_EXTRACT_BITS` are the generic IBM-bit-numbering extractors used by the rest of the header.
- Status-query macros such as `_TEXASR_FAILURE_CODE`, `_TEXASR_DISALLOWED`, `_TEXASR_NESTING_OVERFLOW`, `_TEXASR_FOOTPRINT_OVERFLOW`, `_TEXASR_TRANSACTION_CONFLICT`, `_TEXASR_ABORT`, `_TEXASR_FAILURE_SUMMARY`, `_TEXASR_TFIAR_EXACT`, and `_TEXASR_TRANSACTION_LEVEL` expose individual architectural fields.

## Control Flow
There are no functions and no runtime branches beyond macro expansion. User code or higher-level headers pass raw TEXASR, TEXASRU, or CR0 values into these macros, which shift and mask the requested architectural bits.

## Dependencies
- Includes `<stdint.h>` for fixed-width integer and pointer-sized types.
- Assumes HTM-related builtin support and architecture mode are enabled by the compiler driver through `__HTM__`.
- Designed to be consumed by higher-level wrappers such as `htmxlintrin.h`.

## Integration Points
- Acts as the foundational status-decoding layer for RS/6000 HTM runtime intrinsics.
- Used by transactional wrappers that snapshot TEXASR/TFIAR and need symbolic access to abort/failure fields.
- Exposes IBM ISA bit numbering directly, matching the architecture documentation rather than hiding it behind an opaque API.

## Risks
- The macros use integer shifts like `1 << (SIZE)` in an untyped expression, which relies on small field widths and would be fragile if reused for wider extractions.
- Bit numbering is IBM-specific and reversed relative to more common least-significant-bit numbering, making misuse easy if callers are not careful.
- The header encodes architectural field names directly; ISA revisions could require updates to keep the symbolic macros accurate.

## Test/Build Signals
- Inclusion tests should fail cleanly when `__HTM__` is not enabled and succeed when HTM target options are active.
- Unit-style compile tests can verify that the extraction macros decode known TEXASR/TEXASRU sample values correctly.
- Integration tests through higher-level HTM wrappers are the main practical signal, since those wrappers consume these macros heavily.
