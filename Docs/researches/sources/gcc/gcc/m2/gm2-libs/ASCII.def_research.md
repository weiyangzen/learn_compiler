# Research: sources/gcc/gcc/m2/gm2-libs/ASCII.def

## Purpose
`ASCII` exists to all ascii constants.

## Important APIs/data structures
- qualified export surface includes nul, soh, stx, etx, eot, enq, ack, bel, ....
- Constant surface: `nul, eot, bs, np, dle, dc4, ...`.

## Control flow
- This definition module is declarative. Its only control structure is the ordering of type, constant, and procedure declarations that an implementation module must honor.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `ASCII` is typically consumed as a utility layer for argument handling, string/data conversion, random values, or environment access.

## Risks
- Conversion and string/argument utilities are sensitive to bounds, encoding assumptions, and caller-provided buffer sizes.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
