# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_pack_dev.h

## Purpose
Declares the device-number packing interface and a NetBSD-specific bit-layout helper used by the corresponding implementation file.

## Important APIs/data structures
- `typedef dev_t pack_t(int, unsigned long [], const char **);` defines the packer function signature.
- `pack_find(const char *)` returns a packer by named format.
- `pack_native` exposes the host-native packer.
- `major_netbsd`, `minor_netbsd`, and `makedev_netbsd` macros encode/decode NetBSD device numbers.

## Control flow
This header is purely declarative. Callers use `pack_find` or `pack_native` and then invoke a returned `pack_t` implementation with a field count, numeric tuple, and output error pointer.

## Dependencies
- Requires `dev_t` and fixed-width integer types from platform headers included earlier in translation units.
- Backed by `archive_pack_dev.c` for behavior.

## Integration points
Imported by libarchive components that need to reconstruct `dev_t` values from archive metadata. The NetBSD helper macros are also used internally by the implementation file.

## Risks
The interface exposes raw arrays and an out-parameter error string instead of a richer status object, so misuse is easy. Because the header assumes platform typedefs are already available, include ordering matters.

## Test/build signals
Compilation requires `dev_t` visibility and consistent prototypes with `archive_pack_dev.c`. Runtime confidence comes from device-number packing tests in the implementation layer.

