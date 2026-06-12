# Research: sources/coccinelle/bundles/parmap/parmap/src/bytearray.mli

## Purpose
Declares a byte-oriented bigarray utility layer used by Parmap for shared-memory storage, marshaling, and float-array conversions.

## Important APIs/Data Structures
- `type t` is a `Bigarray.Array1` of unsigned bytes.
- `type tf` is a float64 `Bigarray.Array1`.
- Constructors and converters: `create`, `of_string`, `mmap_of_string`, `of_floatarray`, `to_floatarray`, `to_this_floatarray`.
- Buffer operations: `blit_from_string`, `prefix`.
- Marshaling helpers: `marshal`, `unmarshal`, `marshal_to_buffer`.

## Control Flow
The interface suggests two main usage modes: treat bytearrays as mutable binary buffers, or treat them as serialized shared-memory containers for OCaml values and float vectors.

## Dependencies
Relies on `Bigarray`, `Unix`, and `Marshal`.

## Integration Points
This is infrastructure for Parmap's inter-process communication and shared buffers, especially the optimized float-array path documented in `parmap.mli`.

## Risks
The abstraction exposes low-level buffer semantics, so callers can misuse offsets, sizes, or marshaled payload assumptions. Memory-mapped usage is inherently platform-sensitive.

## Test/Build Signals
Signature compatibility with the implementation and successful use by Parmap's float-array features are the main signals. C stub linkage is also required for the declared functionality to work.
