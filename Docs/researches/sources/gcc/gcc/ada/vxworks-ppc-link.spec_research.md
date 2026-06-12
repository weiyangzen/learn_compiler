# Research: sources/gcc/gcc/ada/vxworks-ppc-link.spec

## Purpose
This GCC specs fragment injects extra library search paths for VxWorks PPC RTP links.

## Important APIs/data structures
- Defines a `*lib:` specs stanza.
- Uses `%{mrtp:%{!shared:...}}` to activate only for RTP, non-shared links.
- Resolves the library directory via `%:if-exists-else` over two `WIND_BASE`-relative candidates.

## Control flow
- GCC specs processing conditionally appends `-L` flags when `-mrtp` is active and `-shared` is absent.
- The `if-exists-else` form picks the first available PPC32 common library path under `WIND_BASE`.

## Dependencies
- Consumed by GCC's specs engine, not by C code.
- Depends on the `WIND_BASE` environment and VxWorks installation layout.

## Integration points
- Affects linker invocation for Ada/GCC builds targeting VxWorks PPC RTPs.
- Complements runtime objects like `sysdep.c` and `vx_stack_info.c` by ensuring the proper system libraries are discoverable.

## Risks
- Hardcoded VxWorks directory conventions can drift across releases or vendor packaging.
- If `WIND_BASE` is unset or the probed paths change, link failures will occur late in the build.

## Test/build signals
- Validation is purely integration-level: GCC must expand the spec correctly and link RTP binaries successfully.
- The tiny file size and declarative content make manual review the primary maintenance tool.
