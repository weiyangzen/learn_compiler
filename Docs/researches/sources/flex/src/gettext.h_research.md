# Research: sources/flex/src/gettext.h

## Purpose
This convenience header abstracts GNU gettext usage so flex can compile with or without NLS support. It provides pass-through macros when localization is disabled and exposes `gettext_noop` for message extraction.

## Important APIs/data structures
- When `ENABLE_NLS` is set, includes `<libintl.h>`.
- Otherwise defines no-op macros for `gettext`, `dgettext`, `ngettext`, `textdomain`, and related functions.
- Defines `gettext_noop(String)` marker macro.

## Control flow
- Preprocessor-only branch selects real gettext declarations or stub macros.

## Dependencies
- Depends on `ENABLE_NLS` configuration generated from the build system.

## Integration points
- Included indirectly through `flexdef.h` when localization is enabled.
- Supports both runtime translation and xgettext-style message extraction workflows.

## Risks
- Macro-based stubbing can hide type mistakes if callers assume runtime translation side effects.
- The header must remain compatible with generated `config.h` feature flags.

## Test/build signals
- This file’s presence, plus gettext setup in `configure.ac`, shows localization is a supported project feature rather than an optional afterthought.
