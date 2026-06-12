# Research: sources/bison/m4/bison-i18n.m4

## Purpose
This Autoconf macro determines whether Bison-generated parsers should enable runtime message internationalization and where Bison's locale catalog lives. Its purpose is to connect GNU gettext configuration with parser runtime definitions like `YYENABLE_NLS` and `BISON_LOCALEDIR`.

## Important APIs/Data Structures
The exported interface is `BISON_I18N`. Internally it uses shell variables `USE_NLS`, `YACC`, `BISON`, `BISON_LOCALEDIR`, `BISON_USE_NLS`, and `LINGUAS`, plus Autoconf primitives `AC_SUBST` and `AC_DEFINE`.

## Control Flow
When invoked after `AM_GNU_GETTEXT`, the macro verifies that `USE_NLS` is available, probes the configured parser generator for `--print-localedir`, stores the result in `BISON_LOCALEDIR`, and then decides whether runtime NLS should actually be enabled based on locale-directory availability and the user's `LINGUAS` preferences. If enabled, it defines `YYENABLE_NLS` for generated parsers.

## Dependencies
It depends on Autoconf, gettext setup, and a Bison or yacc-compatible executable that may support `--print-localedir`. The shell fallback logic considers both `YACC` and `BISON` because different configure macros may define one or the other.

## Integration Points
This macro integrates with runtime consumers like `sources/bison/examples/c/bistromathic/parse.y`, which conditionally uses `YYENABLE_NLS`, `BISON_LOCALEDIR`, and locale-domain bindings. It is the configure-time origin of those parser-side i18n settings.

## Risks
The main risk is tool mismatch: if `YACC` points at something that claims yacc compatibility but does not implement `--print-localedir`, locale setup may be silently disabled. The user-language selection logic is also easy to misread because it intentionally avoids enabling catalogs unless they are both available and wanted.

## Test/Build Signals
Signals include `AC_SUBST([BISON_LOCALEDIR])`, optional `AC_DEFINE([YYENABLE_NLS], 1, ...)`, and configure-time failure if the macro is used without prior gettext initialization. Those outputs determine whether generated parsers compile with runtime translation support.
