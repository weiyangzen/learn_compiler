# Research: sources/cmake/Tests/CMakeLib/testEncoding.cxx

## Purpose
Standalone utility that reads a UTF-8 file and writes it back to stdout, optionally transcoding to a chosen Windows code page.

## Important APIs/Data Structures
- Command-line arguments: `<encoding> <file>`.
- Windows APIs `GetConsoleOutputCP`, `GetACP`, `MultiByteToWideChar`, and `WideCharToMultiByte`.
- `cmsys::ifstream`.

## Control Flow
- Validates argument count and prints usage on failure.
- On Windows, maps an encoding label such as `UTF8`, `ANSI`, or `OEM` to a code page, with console/ACP fallback.
- Reads the whole file into a `std::string`.
- On Windows, converts from UTF-8 to wide characters and then to the selected code page.
- Prints the resulting text and exits with status `0`, or returns `2` if the file cannot be opened.

## Dependencies
- Includes `cmsys/FStream.hxx` and optional `<windows.h>`.

## Integration Points
- Built as its own executable from `Tests/CMakeLib/CMakeLists.txt`.
- Supports encoding-related tests outside the aggregated launcher, likely where raw process stdout matters.

## Risks
- Assumes input text is UTF-8 before optional Windows recoding.
- Windows-only transcoding path has several fallbacks and can silently leave text unchanged if conversion setup fails.

## Test/Build Signals
- Standalone executable with explicit usage and error exit codes.
- Cross-platform behavior differs: non-Windows simply echoes the file bytes.
