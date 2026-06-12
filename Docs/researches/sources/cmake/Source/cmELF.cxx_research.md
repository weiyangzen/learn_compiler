# Research: sources/cmake/Source/cmELF.cxx

## Purpose
Implements a lightweight ELF parser capable of validating ELF files, reading section headers and dynamic entries, extracting SONAME/RPATH/RUNPATH strings, encoding dynamic entries, and printing basic file information.

## Important APIs/Data Structures
- Public `cmELF` methods delegate into `cmELFInternal`.
- `cmELFInternal` abstract base encapsulates byte order, stream ownership, file type, machine, and dynamic-string cache.
- `cmELFInternalImpl<Types>` specializes for 32-bit and 64-bit ELF formats.
- Safety limits: `kMaxSections`, `kMaxSectionSize`, `kMaxDynamicEntries`.
- Key methods: `LoadDynamicSection`, `GetDynamicEntries`, `EncodeDynamicEntries`, `GetDynamicSectionString`.

## Control Flow
The constructor opens the file, validates the ELF identification bytes, determines class and byte order, and instantiates the 32-bit or 64-bit parser. The parser reads the main header, determines file type, loads section headers, and lazily loads the dynamic section on demand. String lookups consult the dynamic section's linked string table, caching results by tag.

## Dependencies
Depends on `cmelf` ELF structure headers, `kwiml` endianness macros, file streams, and small container utilities from `cm`.

## Integration Points
This parser is suited for build/install tooling that needs to inspect or patch ELF metadata such as RPATH or SONAME without invoking external tools. The encoded dynamic-entry output also supports rewriting scenarios.

## Risks
Parsing untrusted binaries is inherently risky, but this implementation mitigates some denial-of-service vectors with explicit size caps. Still, it performs manual stream seeks, byte swapping, and string-table traversal, so malformed inputs can exercise subtle edge cases.

## Test/Build Signals
Key signals include invalid-identification rejection, 32/64-bit handling, endianness swapping, dynamic-section presence/absence, string-tag extraction, MIPS detection, and size-limit failures on malformed files.
