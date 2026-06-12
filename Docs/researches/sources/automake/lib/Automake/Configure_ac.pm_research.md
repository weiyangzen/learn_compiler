# Research: sources/automake/lib/Automake/Configure_ac.pm

## Purpose
This small helper module locates `configure.ac` or legacy `configure.in`, warning about obsolete naming and rejecting ambiguous or missing configurations when required.

## Important APIs/data structures
- Exported functions are `find_configure_ac` and `require_configure_ac`.
- The only persistent logic is path construction for `configure.ac` and `configure.in` under an optional directory argument.
- Diagnostics are emitted through `msg` and `fatal` from `Automake::Channels`/`Automake::ChannelDefs`.

## Control flow
`find_configure_ac` canonicalizes candidate paths, checks for `configure.in`, emits an `obsolete` warning when present, warns on the unsupported dual-file case, and returns `configure.ac` if both exist or the legacy filename if only that file exists. If neither exists it still returns the canonical `configure.ac` path. `require_configure_ac` wraps that lookup and turns absence into a fatal error.

## Dependencies
- Uses `Exporter`, `Automake::ChannelDefs`, and `Automake::Channels`.
- Relies on `File::Spec` path routines indirectly through fully qualified calls.

## Integration points
This module is the executable counterpart to the planning note about `configure.in` deprecation. Front-end tools can call it to centralize filename selection and consistent warning behavior.

## Risks
- Returning a canonical `configure.ac` path even when no file exists is convenient for callers but can hide absence unless they explicitly check or use `require_configure_ac`.
- Dual-file trees are only warned about, not rejected, so downstream code must tolerate proceeding with `configure.ac`.

## Test/build signals
- The key signals are emitted diagnostics: obsolete warning for `configure.in`, unsupported warning when both files exist, and a fatal error when `require_configure_ac` finds neither file.
