# Research: sources/cmake/Source/cmMachO.h

## Purpose
`cmMachO.h` declares a small parser-facing wrapper for Mach-O binaries. It exposes a validity/error interface, architecture/header inspection, install-name extraction, and formatted reporting, while hiding parsing details behind a private implementation object.

## Important APIs/Data Structures
- `cmMachO`: main facade object constructed from a filename.
- `cmMachO::MachHeader`: compact record containing `CpuType`, `CpuSubType`, and `FileType`.
- `cmMachO::StringList`: typedef-like subclass of `std::vector<std::string>` used for architecture names.
- `GetErrorMessage()`: returns parser failure context.
- `operator bool()` and private `Valid()`: idiomatic success check for callers.
- `GetInstallName(std::string&)`: extracts the install name embedded in the binary.
- `GetHeaders()` / `GetArchitectures()`: expose parsed architecture metadata.
- `PrintInfo(std::ostream&)`: debugging/reporting surface.
- `Internal`: `std::unique_ptr<cmMachOInternal>` keeps parsing implementation out of the header.

## Control Flow
Construction is file-driven: callers pass a Mach-O path to `cmMachO(char const* fname)`, the implementation parses/populates internal state, and later queries read from cached results. Public operations are read-only except for `GetInstallName`, which fills an output parameter. Validity is meant to be checked before relying on parsed data, either through `operator bool()` or the private `Valid()` path used internally.

## Dependencies
- `mach/machine.h` for Apple CPU type/subtype definitions.
- `cmConfigure.h` for build configuration.
- Standard library types: `std::unique_ptr`, `std::vector`, `std::string`, `std::ostream`.
- Compile-time gate: `CMake_USE_MACH_PARSER` must be enabled or inclusion fails with `#error`.

## Integration Points
This header is a narrow interface layer between CMake code and a Mach-O parser implementation (`cmMachOInternal`). Any component that needs to inspect Apple binary architectures or install names can depend on this class without knowing Mach-O parsing internals.

## Risks
- Platform specificity is explicit: this interface only exists when Mach parsing support is enabled.
- The header exposes only coarse validity/error reporting, so callers must remember to check validity before using headers or install names.
- `GetHeaders()` returns a copy of the header vector, which is simple but may be slightly heavier for repeated calls.

## Test/Build Signals
- Strong build signal: the file hard-fails compilation unless `CMake_USE_MACH_PARSER` is defined.
- The PIMPL design suggests unit/integration coverage should focus on public behavior: invalid file handling, header enumeration, architecture naming, and install-name extraction.
- Presence of `PrintInfo` indicates a diagnostic surface that can be exercised in parser-focused tests.
