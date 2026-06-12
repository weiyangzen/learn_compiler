# Research: sources/automake/lib/Automake/ChannelDefs.pm

## Purpose
This module defines Automake's named diagnostic channels and provides user-facing helper routines for common error, warning, verbosity, and warning-category policy management.

## Important APIs/data structures
- Exported functions are `prog_error`, `error`, `fatal`, `verb`, `switch_warning`, `parse_WARNINGS`, `parse_warnings`, `merge_WARNINGS`, and `set_strictness`.
- It registers channel names such as `fatal`, `error`, `automake`, `cross`, `gnu`, `obsolete`, `portability`, `syntax`, `unsupported`, `verb`, and `note`.
- State includes package-global `$_werror` plus imported `Automake::Channels` globals like `$warnings_are_errors` and `$exit_code`.

## Control flow
At load time the module registers all standard channels and sets default headers for warning/error/fatal types. The wrapper functions forward to `Automake::Channels::msg`. `switch_warning` toggles channel visibility or warning-to-error behavior, with special coupling between `portability`, `portability-recursive`, and `extra-portability`. `parse_WARNINGS` consumes the environment variable while deferring final `-Werror` activation, `parse_warnings` applies command-line categories and unknown-category diagnostics, `merge_WARNINGS` computes a merged environment value, and `set_strictness` configures GNU/gnits/foreign defaults.

## Dependencies
- Depends on `Automake::Channels` for the underlying message engine and `Automake::Config` for package metadata like `$PACKAGE_BUGREPORT`.
- Uses threads conditionally when `$perl_threads` is enabled.

## Integration points
This module is the policy layer consumed by front-end tools such as `automake` and helper modules like `Configure_ac.pm`. It centralizes the mapping from command-line warning options and strictness modes to concrete channel behavior.

## Risks
- Warning-category interactions are nontrivial; the portability-related categories intentionally cascade in one direction but not another.
- Because unknown warning categories are downgraded to `unsupported` diagnostics, callers can miss typos if that category is silent.
- Thread-aware verbosity prepends thread IDs only when threaded Perl is active, which can create output variance across environments.

## Test/build signals
- Signals are diagnostic behavior rather than build artifacts: correct warning visibility for `gnu`, `gnits`, and `foreign`, correct `-Werror` promotion, and stable `automake --help` warning-category text from `usage()`.
