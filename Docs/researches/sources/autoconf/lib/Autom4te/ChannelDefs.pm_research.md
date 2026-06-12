# Research: sources/autoconf/lib/Autom4te/ChannelDefs.pm

## Purpose
`Autom4te::ChannelDefs` defines the standard diagnostic channels used by Autom4te/Automake-derived tools and provides higher-level helpers for warning-category policy, strictness modes, and shorthand diagnostic emission.

## Important APIs/Data Structures
Important APIs are `prog_error`, `error`, `fatal`, `verb`, `switch_warning`, `parse_WARNINGS`, `parse_warnings`, `merge_WARNINGS`, `usage`, and `set_strictness`. The file registers named channels like `fatal`, `error`, `obsolete`, `portability`, `unsupported`, `verb`, and `note`, and maintains `$_werror` as deferred `-Werror` state. It also consults `$warnings_are_errors` and `$exit_code` from `Autom4te::Channels`.

## Control Flow
At load time it optionally enables Perl thread support, registers all standard channels, and sets default headers for warning/error/fatal channel types. Runtime helpers then mutate channel configuration: `switch_warning` toggles warning categories, handles special `all`/`none`/`error` cases, and applies coupling rules between `portability`, `portability-recursive`, and `extra-portability`. `parse_WARNINGS` reads the environment first, recording but deferring `error`; `parse_warnings` applies command-line categories afterward so CLI arguments win. `set_strictness` maps `gnu`, `gnits`, and `foreign` to channel visibility/type policies.

## Dependencies
It depends on `Autom4te::Channels` for the underlying channel registry and message transport, and on `Autom4te::Config` for `$PACKAGE_BUGREPORT` and `$perl_threads`. Optional thread support comes from Perl's `threads` module.

## Integration Points
This module is the public face of diagnostics for the surrounding Perl tools. CLI layers call `parse_WARNINGS` and `parse_warnings`; lower-level code uses `error`, `fatal`, or `verb`; and strictness-sensitive tools can switch between GNU/GNITS/foreign policy bundles.

## Risks
Warning behavior is stateful and global, so order matters: environment parsing, strictness setup, and command-line parsing can all reconfigure the same channels. The portability-category coupling is intentionally nontrivial and can surprise maintainers who assume categories are independent. Thread-aware output changes message text by prefixing thread IDs when enabled.

## Test/Build Signals
Diagnostic headers, category usage text, and the observable effect of `WARNINGS`, `-W...`, and strictness modes are the main signals. Internal-error output should include the configured bug-report address, and `-Werror` should both escalate warning exit status and install a `__WARN__` hook for raw Perl warnings.
