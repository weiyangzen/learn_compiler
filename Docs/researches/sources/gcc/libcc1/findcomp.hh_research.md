# Research: sources/gcc/libcc1/findcomp.hh

## Purpose
This header declares the public compiler-discovery helper used by the GDB-side libcc1 code. It exposes a single function that maps a compiled regex to a discovered compiler pathname.

## Important APIs/Data Structures
- Declaration: `bool find_compiler(const regex_t &regexp, std::string *result);`
- Input contract: caller provides a prepared `regex_t`.
- Output contract: on success, `*result` receives the discovered path.

## Control Flow
1. Callers prepare a regex describing acceptable compiler executable names.
2. They invoke `find_compiler`.
3. The implementation in `findcomp.cc` scans `PATH` and updates the output string on success.

## Dependencies
- Requires `regex_t` and `std::string` to be visible before inclusion or through transitive includes in callers.
- Implementation lives in `findcomp.cc`.

## Integration Points
- Used by compiler-selection logic in the GDB-side launcher path.
- Part of the boundary between regex-based driver selection and the later `execvp` launch flow.

## Risks
- The header relies on external include order for regex and string type definitions.
- Because it exposes only success/failure, callers cannot distinguish “regex bad,” “PATH unset,” and “no match found.”

## Test/Build Signals
- Header-level build signal: missing include prerequisites in consumers will surface here.
- Runtime signal comes entirely from the corresponding implementation; this declaration is a thin API surface.
- Any signature drift would break compiler-discovery users at compile time.
