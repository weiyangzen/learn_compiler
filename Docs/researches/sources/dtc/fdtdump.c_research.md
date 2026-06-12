# Research: sources/dtc/fdtdump.c

## Purpose
Implements a low-level debugging utility that decodes a DTB blob directly and prints a DTS-like structural dump together with header metadata and optional parser-trace offsets.

## Important APIs/Data Structures
- `dump_blob()` is the core decoder/printer.
- `tagname()` maps FDT tags to readable names for debug traces.
- `valid_header()` performs basic sanity checks before decoding.
- CLI flags: `-d/--debug` for offset tracing and `-s/--scan` to search for an embedded FDT inside a larger binary.

## Control Flow
- `main()` prints a warning that `fdtdump` is for debugging, parses CLI flags, reads the file with `utilfdt_read()`, optionally scans for an embedded FDT magic value, validates the header, then calls `dump_blob()`.
- `dump_blob()` prints header fields, memory reservations, and then walks the structure block tag by tag, decoding begin/end nodes, properties, and NOP entries.

## Dependencies
- Uses libfdt and FDT header definitions directly.
- Depends on `util.h` helpers such as `utilfdt_read()`, `utilfdt_print_data()`, `usage()`, and `die()`.

## Integration Points
- Built as a standalone utility via `Makefile.utils`.
- Shares common CLI/usage infrastructure with other dtc utilities.

## Risks
- The tool intentionally operates at a low level and aborts on unknown tags or invalid headers; it is not a forgiving recovery tool.
- The scan mode uses a simple magic-byte search, so false positives are possible until `valid_header()` rejects them.

## Test/Build Signals
- Included in the utility build manifest and therefore compiled in make/Meson CI.
- The source itself advertises that `dtc -I dtb -O dts` is the preferred general decompiler path, positioning `fdtdump` as a debugging aid.
