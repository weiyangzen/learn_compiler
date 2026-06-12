# Research: sources/autoconf/lib/autoconf/autoupdate.m4

## Purpose
`autoupdate.m4` defines the machinery for marking macros obsolete while keeping them usable under `autoconf` and transformable under `autoupdate`.

## Important APIs/Data Structures
The key macros are `AU_DEFINE`, `AU_DEFUN`, `AU_ALIAS`, and `_AU_ALIAS_BODY`. `AU_DEFUN` carries four dimensions of data: obsolete name, replacement expansion, optional manual-update message, and optional `silent` flag controlling whether `autoconf` emits generic obsolescence warnings.

## Control Flow
`AU_DEFUN` emits three coordinated definitions: a trace-only `AU_DEFINE` for autoupdate replacement, a one-shot `_au_warn_NAME` helper that suppresses repeated manual-update warnings during autoupdate runs, and the normal `AC_DEFUN` definition used by autoconf, which optionally emits a generic obsolete warning before expanding to the replacement code. `AU_ALIAS` is a specialized wrapper for straight renames that preserves zero-argument calls as bare macro names instead of synthetic empty-argument calls.

## Dependencies
It relies on M4 primitives like `m4_ifval`, `m4_warn`, `m4_warning`, `m4_case`, and `m4_fatal`, plus `AC_DEFUN` from the general Autoconf macro layer. The real consumer of the trace-only path is the `autoupdate` program.

## Integration Points
Other macro files use `AU_DEFUN` heavily to preserve legacy entry points such as `AC_LANG_C`, `AC_LANG_ERLANG`, and older compiler-detection cache names. This module is therefore the compatibility bridge between old `configure.ac` syntax and current macro bodies.

## Risks
The dual behavior for autoconf versus autoupdate is quote-sensitive and nontrivial; small quoting mistakes would either break live expansion or generate incorrect replacements in updated `configure.ac` files. Because messages for manual follow-up are embedded into transformed output, maintainers must keep them actionable and current.

## Test/Build Signals
Signals include generic obsolete warnings during `autoconf`, one-time manual warnings during `autoupdate`, and correct rewritten macro calls in updated `configure.ac` output, especially for alias-style replacements that preserve call syntax.
