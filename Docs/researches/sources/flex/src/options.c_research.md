# Research: sources/flex/src/options.c

## Purpose
This file declares the canonical command-line option table for `flex`. It maps user-facing short and long options to internal `OPT_*` enum values and embeds help text for options that should appear in generated usage output.

## Important APIs/Data Structures
- Primary exported symbol:
  - `optspec_t flexopts[]`
- Data contract:
  - each row defines `opt_fmt`, `r_val`, and optional `desc`
- Option groups represented here include:
  - scanner width and compression
  - C/C++/backend selection
  - reentrant/Bison integration
  - output filenames and prefixing
  - header/tables generation
  - selective `yy*` API suppression flags

## Control Flow
1. `main.c` initializes the option scanner with `scanopt_init(flexopts, ...)`.
2. `scanopt.c` parses argv entries against this table and returns `OPT_*` values.
3. `main.c` switches on those values to mutate `ctrl`, `env`, filenames, backend choice, and diagnostics.
4. `scanopt_usage()` uses the same table to render help text, alias grouping, and descriptions.

## Dependencies
- Includes `options.h`.
- Depends on `optspec_t` from `scanopt.h`.
- Must stay synchronized with:
  - `enum flexopt_flag_t` in `options.h`
  - argument handling switch logic in `main.c`
  - `%option` keyword handling in `scan.l`

## Integration Points
- This is the runtime CLI contract for the `flex` binary.
- It overlaps intentionally with scanner-source `%option` directives, which are parsed separately but should produce equivalent control-state effects.
- Option rows with aliases allow multiple spellings to normalize to one semantic flag.

## Risks
- The source comment explicitly warns about synchronization drift; a new option added here but not to `main.c` or `scan.l` will parse but not behave correctly.
- Some options take required or optional arguments in subtly different formats; incorrect `opt_fmt` strings can alter how `scanopt.c` tokenizes argv.
- The long list of `--noyy*` flags means omissions are easy and regressions are hard to spot without broad generator-output tests.

## Test/Build Signals
- `--help`, `--version`, prefix, header, table, reentrant, and backend tests all depend on this table being complete and correctly aliased.
- `sources/flex/tests/Makefile.am` includes dedicated coverage for headers, prefixes, Bison integration, `top`, serialized tables, and reentrant scanners, all of which map back to options declared here.
