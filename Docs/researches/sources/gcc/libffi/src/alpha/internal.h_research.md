# Research: sources/gcc/libffi/src/alpha/internal.h

## Purpose
This header defines the private return/load code encoding used by the Alpha backend. It is the compact shared vocabulary between `src/alpha/ffi.c` and `src/alpha/osf.S` for how return values are stored and later reloaded.

## Important APIs/Data Structures
It defines `ALPHA_ST_*` store codes, `ALPHA_LD_*` load codes, `ALPHA_ST_SHIFT`, `ALPHA_LD_SHIFT`, `ALPHA_RET_IN_MEM`, and `ALPHA_FLAGS(S, L)`. Together these let the C backend pack both outbound-store and inbound-load behavior into one integer field.

## Control Flow
There is no runtime logic here. The C backend writes `cif->flags` using `ALPHA_FLAGS`, and the assembly code decodes the high and low portions to decide how to store call results and how to reload closure callback results.

## Dependencies
It is private to the Alpha backend and consumed directly by `ffi.c` and `osf.S`. The meaning of the codes is reflected in both the C return classifier and the Alpha jump tables.

## Integration Points
This header is the synchronization point between Alpha call marshalling and Alpha assembly epilogues. It also indirectly shapes closure behavior because `ffi_closure_osf_inner` returns the encoded load code the assembly epilogue interprets.

## Risks
Because the encoding is positional and bit-packed, any drift between C and assembly is catastrophic and hard to debug. The distinction between register-returned values and `ALPHA_RET_IN_MEM` is especially important because it changes argument layout too.

## Test/Build Signals
The relevant signal is whether Alpha direct calls and closures return the correct scalar, float, complex, and structure values. Build success alone is not enough because the codes can compile while still being semantically mismatched.
