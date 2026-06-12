# Research: sources/gcc/gcc/m2/mc-boot/GFpuIO.h

## Purpose
`GFpuIO.h` declares the public numeric text I/O interface for floating-point and long-integer values in the GNU Modula-2 runtime.

## Important APIs/data structures
- Declares real-number helpers: `FpuIO_ReadReal`, `FpuIO_WriteReal`, `FpuIO_StrToReal`, `FpuIO_RealToStr`.
- Declares long-real helpers: `FpuIO_ReadLongReal`, `FpuIO_WriteLongReal`, `FpuIO_StrToLongReal`, `FpuIO_LongRealToStr`.
- Declares long-integer helpers: `FpuIO_ReadLongInt`, `FpuIO_WriteLongInt`, `FpuIO_StrToLongInt`, `FpuIO_LongIntToStr`.
- No public structs or enums are defined; the interface is purely procedural.

## Control flow
- The header encodes three conversion directions for each numeric family: interactive read, interactive write, and string conversion.
- Signature symmetry shows the implementation is intended as a lightweight façade over shared parsing/formatting code rather than a stateful subsystem.

## Dependencies
- Includes `config.h`, `system.h`, and `<stdbool.h>`.
- Uses the generated `_FpuIO_C` / `EXTERN` declaration model.

## Integration points
- Higher-level text I/O and runtime library code include this header when they need numeric conversion without directly depending on `GStringConvert`.
- The C-linkage declarations allow generated bootstrap code to call these routines directly.

## Risks
- The interface does not expose parse-success indicators, so callers can only inspect the output values, not whether parsing was exact.
- Output width/fraction parameters are unchecked at the interface level and rely on implementation-side conversion behavior.

## Test/build signals
- The uniform header surface suggests regression tests should verify consistency across the read/write/to-string/from-string families.
- Because the interface is procedural and stateless, linkage and symbol availability are the main build concerns.
