# Research: sources/gcc/gcc/diagnostics/color.cc

## Purpose
Implements terminal color and URL capability selection for diagnostics output. It parses `GCC_COLORS`, decides whether color/URL escapes should be enabled, and provides category-to-SGR lookup used by the rest of the diagnostics printers.

## Important APIs/Data Structures
The file-level default table `gcc_color_defaults` maps semantic names such as `error`, `diff-hunk`, and `fixit-delete` to SGR sequences. `diagnostic_color_dict` owns parsed entries and supports envvar overrides. Public functions are `colorize_start`, `colorize_stop`, `colorize_init`, and `determine_url_format`.

## Control Flow
Initialization builds the singleton color dictionary on first use. `parse_gcc_colors` reads `GCC_COLORS`; empty string disables color entirely, recognized `name=value` pairs override defaults, and unknown names are ignored for forward compatibility. Auto mode gates color on TTY/terminal checks and gates URLs on additional environment heuristics and Windows VT support. Rendering code later calls `colorize_start/stop` around semantic spans.

## Dependencies
Uses `diagnostics/color.h`, `diagnostics/url.h`, `label-text.h`, `color-macros.h`, platform-specific console APIs on MinGW, libc env/tty checks, and selftest support.

## Integration Points
`diagnostics::context::color_init` and `urls_init` call into this file and copy the result into all sinks that follow the reference printer. Diff output in `changes.cc` and locus/message printing elsewhere rely on the symbolic color names declared here.

## Risks
Global singleton state (`g_color_dict`) means initialization ordering matters and is process-wide. Auto-detection is environment-sensitive and intentionally heuristic, so odd terminals can still misrender. URL enabling is conservative to avoid printing garbage on known-bad terminals.

## Test/Build Signals
Includes `CHECKING_P` tests for empty/default color dictionaries and envvar override parsing. The absence of broader terminal integration tests means platform regressions likely surface only in interactive use or sink-level tests.
