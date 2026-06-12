# Research: sources/bison/src/i18n-strings.c

## Purpose
This file exists only to expose otherwise-generated message strings to gettext extraction. Bison emits certain builtin token names only in generated parsers, and those generated files are not stable enough to serve as a durable translation source, so this file anchors the messages in the shipped tree.

## Important APIs/Data Structures
There is no callable API. The only data is a private `static const char *const msgid[]` array containing `N_("end of file")` and `N_("invalid token")`.

## Control Flow
There is no runtime control flow because the file is not compiled into the program. Its effect is build-time only: gettext tooling scans it and records the message identifiers.

## Dependencies
It includes `<config.h>` solely to satisfy syntax checking and `N_` macro availability during tooling passes.

## Integration Points
The file complements token-label generation in parser output code, particularly places like `output.c` that expose user-visible token names. It also interacts with distribution behavior described in its comment: `parse-gram.c` regeneration for `make dist` should not force translation catalog churn.

## Risks
Because it is decoupled from the runtime code, it can drift out of sync if new builtin token strings are added elsewhere and not mirrored here. The comment explains a specific build/distribution pain point, so changing that workflow without revisiting this file could reintroduce translation-update instability.

## Test/Build Signals
`local.mk` places this file in `EXTRA_DIST`, not `src_bison_SOURCES`, confirming it is distributed but not compiled. The main validation signal is translation tooling behavior: `update-po` should still see the builtin token strings without depending on generated source locations.
