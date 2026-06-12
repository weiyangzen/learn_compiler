# Research: sources/bison/src/scan-code-c.c

Purpose
- Acts as a tiny compilation wrapper that pulls the generated scanner implementation at `src/scan-code.c` into a translation unit with the right configuration headers.

Important APIs/Data Structures
- Includes `config.h`, `system.h`, and then `src/scan-code.c`.
- Defines no new functions or data structures of its own.

Control Flow
- There is no local runtime logic; all behavior comes from the generated scanner source included at compile time.

Dependencies
- Depends completely on the generated `src/scan-code.c` artifact and on the portability setup from `system.h`.

Integration Points
- Lets the build compile the scanner as a normal C source file while keeping the generated implementation separate from the handwritten `.l` specification.
- Pairs with `scan-code.l` and `scan-code.h`.

Risks
- Build breaks if `src/scan-code.c` is not generated before compilation or if include paths change.
- Because it is an include wrapper, debugger and diagnostic line mapping depend on the generated file rather than this shim.

Test/Build Signals
- The main signal is build-system correctness: scanner generation must happen before this file is compiled.
- Any scanner behavior tests effectively exercise the included generated file, not the wrapper itself.
