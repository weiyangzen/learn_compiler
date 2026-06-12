# Research: sources/ccache/src/ccache/util/format.hpp
## Purpose
`format.hpp` centralizes fmtlib convenience helpers and custom formatters so the rest of ccache can log and build strings with less repetitive boilerplate.

## Important APIs/Data Structures
The file defines `FMT(...)` and `PRINT(...)` convenience macros, plus `fmt::formatter` specializations for `std::filesystem::path` and `std::error_code`.

## Control Flow
There is no runtime control flow beyond forwarding formatting requests. The custom formatters convert paths to `path.string()` and errors to `code.message()` before delegating to `fmt::formatter<std::string_view>`.

## Dependencies
It depends on `fmt/core.h`, `fmt/format.h`, `<filesystem>`, and `<system_error>`. No internal ccache utilities are required here.

## Integration Points
Nearly every util source in this work item uses `FMT` for error construction or logging. The path and error-code formatters are especially important because they let higher-level code log those types directly.

## Risks
The convenience macros are short and pervasive, so macro name collisions are possible in broader translation units. The filesystem-path formatter materializes `path.string()`, which can impose encoding and allocation costs.

## Test/Build Signals
This file is header-only but tightly coupled to fmtlib availability. Successful builds of logging, file, lock, and IPC modules implicitly validate it.
