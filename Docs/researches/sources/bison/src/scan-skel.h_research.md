# Research: sources/bison/src/scan-skel.h

Purpose
- Declares the entry points and Flex globals for scanning Bison skeleton templates.

Important APIs/Data Structures
- Declares `scan_skel(FILE *)` and `skel_scanner_free(void)`.
- Exposes `skel_in`, `skel_out`, `skel__flex_debug`, and `skel_lineno` to satisfy external references and tooling expectations.

Control Flow
- The public flow is simple: pass an input stream to `scan_skel`, then call `skel_scanner_free` once scanner resources are no longer needed.

Dependencies
- Depends on `FILE` and on a generated scanner implementation that defines the exposed Flex globals.

Integration Points
- Used by the skeleton-processing path that expands template directives into generated parser output files.

Risks
- Exporting Flex globals leaks scanner implementation details into consumers and increases coupling to generated code conventions.

Test/Build Signals
- Build-time consistency between the generated scanner and this header is the main signal.
- Runtime validation focuses on correct template scanning and cleanup.
