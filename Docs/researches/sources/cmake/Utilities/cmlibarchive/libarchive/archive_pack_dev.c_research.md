# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_pack_dev.c

## Purpose
Converts textual major/minor device-number tuples into packed `dev_t` values for multiple historical operating-system encodings.

## Important APIs/data structures
- Exported `pack_native(int, unsigned long[], const char **)` packs using the host platform's native `makedev`/`major`/`minor` macros.
- Static packers implement known encodings: `pack_netbsd`, `pack_freebsd`, `pack_8_8`, `pack_12_20`, `pack_14_18`, `pack_8_24`, and `pack_bsdos`.
- `formats[]`: sorted table mapping format names such as `linux`, `solaris`, `svr4`, and `netbsd` to packer functions.
- `pack_find(const char *name)`: binary-search lookup for the packing routine.
- Error strings report invalid major/minor/unit/subunit fields or too many input fields.

## Control flow
Each packer checks the count of numeric fields, composes a `dev_t` with the format-specific bit layout, then validates round-tripping by unpacking the resulting value with companion `major_*`/`minor_*` macros. If the unpacked values differ, it returns the packed value but also sets an explanatory error string. `pack_bsdos` supports both a two-field and a three-field encoding. `pack_find` uses `bsearch` over the statically sorted format table to hand callers the correct pack function.

## Dependencies
- `archive_pack_dev.h` for the public typedefs and NetBSD helpers.
- Platform headers for `dev_t`, `major`, `minor`, `makedev`, or Windows/QNX alternatives.
- Standard `strcmp` and `bsearch`.

## Integration points
This module is typically used where archive formats encode device numbers textually and libarchive needs to reconstruct `dev_t` values in a target-aware way. The companion header exports the lookup API to the rest of libarchive.

## Risks
Device-number layouts are platform-specific and historically messy; the hard-coded encodings must stay sorted and correct or lookups and packed values fail silently. Some packers return a value even when `*error` indicates truncation or overflow, so callers must check the error channel. Native packing relies on host macros that are notoriously inconsistent across libc variants.

## Test/build signals
Useful tests include lookup of every named format, successful round-tripping for representative major/minor pairs, rejection of too many fields, and overflow cases that trigger error strings. Build sensitivity is high on unusual platforms because the file conditionally chooses among `makedev`, `mkdev`, and OS-specific headers.

