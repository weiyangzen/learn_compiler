# Research: sources/ccache/src/ccache/util/temporaryfile.hpp
## Purpose
The header declares `TemporaryFile`, a move-only holder for a unique temporary file and its open descriptor.

## Important APIs/Data Structures
The type exposes public data members `Fd fd` and `std::filesystem::path path`, the static `create` factory, and `is_tmp_file`. It also defines the temp-file marker infix `.tmp.`.

## Control Flow
The factory pattern forces valid instances to come from `create`, which returns `tl::expected<TemporaryFile, std::string>`. The destructor intentionally does not remove the file; callers own cleanup semantics.

## Dependencies
It depends on `fd.hpp`, `tl::expected`, and standard filesystem/string headers.

## Integration Points
`file.cpp` uses it for atomic copy/write workflows, and other callers can use it whenever they need a uniquely named scratch file plus an open descriptor.

## Risks
Because destruction does not delete the file, callers must not mistake this for a self-cleaning temp file abstraction. The public members make ownership explicit but also expose raw state for misuse.

## Test/Build Signals
Meaningful behavior lives in `temporaryfile.cpp`. Build validation ensures the move-only aggregate and expected-return factory compile across platforms.
