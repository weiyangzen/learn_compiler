# Research: sources/gcc/gcc/m2/pge-boot/Gwrapc.h

## Purpose
Declares the bootstrap C wrapper API used by GNU Modula-2 to reach selected libc functionality without binding Modula-2 sources directly to platform-specific headers and constants.

## Important APIs/data structures
- File/time/user wrappers: `wrapc_strtime`, `wrapc_filesize`, `wrapc_fileinode`, `wrapc_filemtime`, `wrapc_getusername`, `wrapc_getnameuidgid`.
- Math wrappers: `wrapc_signbit*`, `wrapc_isfinite*`, `wrapc_isnan*`.
- Constant accessors: `wrapc_SeekSet`, `wrapc_SeekEnd`, `wrapc_ReadOnly`, `wrapc_WriteOnly`.
- Support typedefs: `PROC_t` and `PROC`, plus `EXTERN` import/export handling.

## Control flow
- This header contains no executable logic.
- Preprocessor branches adapt linkage for C/C++ and definition-vs-declaration mode via `_wrapc_C`.

## Dependencies
- Includes `<stdbool.h>` and `GSYSTEM.h`.
- Consumers depend on host wrappers implemented in `Gwrapc.cc`.

## Integration points
- Intended to be auto-generated from a Modula-2 interface (`wrapc.def` as noted in comments).
- Bridges generated Modula-2 bootstrap code to the host-side implementation file.

## Risks
- The declaration set is broader than the visible implementation in `Gwrapc.cc`; `wrapc_fileinode`, `wrapc_isfinite*`, and `wrapc_isnan*` are declared here but not implemented in the listed companion file.
- Because the header is generated, manual edits can easily be lost or create ABI skew.
- Some return types use `void *` for strings and names, which weakens type safety on the C side.

## Test/build signals
- Inclusion from both C and C++ is part of the contract.
- The strongest build signal is successful link resolution of every declared symbol from the actual wrapper object set.
