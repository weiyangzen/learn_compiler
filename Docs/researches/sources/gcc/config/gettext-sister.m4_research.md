# Research: sources/gcc/config/gettext-sister.m4

## Purpose
`gettext-sister.m4` reuses configuration results from a sibling `gettext` build directory instead of rerunning the full internationalization probe set in every consumer directory.

## Important APIs/Data Structures
Its single macro, `ZW_GNU_GETTEXT_SISTER_DIR`, uses m4-local names `gettext_builddir` and `gettext_cfg`, shell-sources `uninstalled-config.sh` when present, and exports gettext-related substitutions such as `USE_NLS`, `LIBINTL`, `INCINTL`, `GMSGFMT`, `XGETTEXT`, `POSUB`, and catalog metadata.

## Control Flow
The macro first computes the sister build path, then either sources `uninstalled-config.sh` or falls back to bundled `AM_GNU_GETTEXT([external])`. If `USE_NLS=yes`, it defines `ENABLE_NLS`, scans `po/*.gmo` and `po/*.po`, filters them through `LINGUAS`, derives `CATALOGS` and `XLINGUAS`, and sets compatibility variables like `DATADIRNAME`, `INSTOBJEXT`, `GENCAT`, and `CATOBJEXT`.

## Dependencies
It depends on an external `gettext` build artifact format when the sister directory exists, and otherwise on the local gettext macro stack. The catalog discovery logic also depends on conventional `po/` contents and shell tools such as `sed`.

## Integration Points
This macro bridges separate but related configure trees, letting sibling directories share NLS decisions and tool locations. Downstream `po/Makefile` fragments consume the exported catalog and tool variables directly.

## Risks
The sourced `uninstalled-config.sh` is an implicit contract; if its variables change, this macro can silently desynchronize. The catalog scan is path- and shell-pattern-sensitive, and `LINGUAS` matching is substring-based rather than token-aware.

## Test/Build Signals
Useful signals are `checking whether NLS is requested`, the detected `LINGUAS` set, and non-empty gettext tool substitutions. Missing sister data falls back to the larger gettext path rather than failing immediately.
