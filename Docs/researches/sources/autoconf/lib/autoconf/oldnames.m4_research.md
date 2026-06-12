# Research: sources/autoconf/lib/autoconf/oldnames.m4

## Purpose
This file is a compatibility map for obsolete Autoconf and Automake macro names. Its job is not feature detection but translation: it teaches `autoupdate` and old `configure.ac` inputs how to resolve historical names onto current macros.

## Important APIs/data structures
- The file is almost entirely a sequence of `AU_ALIAS(old, new)` declarations.
- The aliases cover message macros, header/program/library checks, type checks, system-feature checks, and several Automake compatibility spellings such as `AM_EXEEXT` and `AM_PROG_INSTALL`.
- A commented-out `AM_PROG_LIBTOOL` alias documents a deliberate gap where compatibility must remain in `libtool.m4` instead of being fully redirected here.

## Control flow
There is no runtime shell control flow in the usual configure sense. The file participates during M4 expansion and autoupdate processing. When an old macro name is encountered, the alias table rewrites it to the modern macro name so the rest of the macro library can handle it.

Because the file is only alias definitions, its operational behavior is simple: load the aliases, let M4 resolve old names to new ones, and rely on the destination macro for all later semantics. The only real branching is implicit in which obsolete names appear in upstream input.

## Dependencies
- Depends on Autoconf’s obsolete-macro framework that defines `AU_ALIAS`.
- The destination macros live across the wider Autoconf macro library, including `headers.m4`, `programs.m4`, `specific.m4`, `types.m4`, and other sibling files.
- Practical correctness depends on `autoupdate` and Autoconf expansion honoring these alias declarations consistently.

## Integration points
- Supports old `configure.ac` files without forcing immediate manual rewrites.
- Provides guidance to `autoupdate`, which can replace obsolete names in generated updates or diagnostics.
- Bridges several modules by forwarding into their current macro entry points.

## Risks
- Alias-only files can conceal semantic drift: an old macro name may imply historical behavior that is no longer exactly matched by the modern replacement.
- The file has to avoid aliasing cases that are still handled better elsewhere, as shown by the `AM_PROG_LIBTOOL` comment.
- If a destination macro changes behavior or becomes obsolete itself, this table can silently point old callers at surprising semantics.

## Test/build signals
- The main signal is successful expansion of obsolete macro names without undefined-macro errors.
- `autoupdate` output using the modern names is an indirect validation signal.
- Failures usually surface as stale names that are not mapped here or as behavioral mismatches after an old macro is redirected.
