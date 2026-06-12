# Research: sources/bison/src/scan-gram-c.c

Purpose
- Serves as the compile-time wrapper that includes the generated grammar scanner implementation from `src/scan-gram.c`.

Important APIs/Data Structures
- Includes `config.h`, `system.h`, and `src/scan-gram.c`.
- Adds no local runtime logic or exported symbols beyond what the generated scanner provides.

Control Flow
- No independent control flow exists here; the translation unit behavior is entirely delegated to the generated scanner source.

Dependencies
- Requires the generated `src/scan-gram.c` file to exist and compile against the current headers.

Integration Points
- Connects the handwritten `scan-gram.l` Flex source to the normal C build pipeline.
- Works with `scan-gram.h` as the public declaration layer.

Risks
- Generation/build ordering is the main hazard; missing or stale generated code will fail compilation or desynchronize scanner behavior from the checked-in `.l` source.

Test/Build Signals
- The wrapper itself is validated by successful scanner generation and compilation.
- Functional lexer tests exercise the included generated scanner rather than this file.
