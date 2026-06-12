# Research: sources/automake/lib/am/local.mk

## Purpose
Packages the stock `.am` Makefile fragments that Automake injects or reads when generating project-specific `Makefile.in` content.

## Important APIs/Data Structures
Defines `amdir = @amdir@` and a `dist_am_DATA` list containing fragments such as `check.am`, `depend.am`, `footer.am`, `lang-compile.am`, `library.am`, `program.am`, `subdirs.am`, and many others.

## Control Flow
This file is declarative: the `dist_am_DATA` assignment enumerates the fragment files to distribute and install. There are no explicit rules here, so the surrounding Automake build system handles copying/installing the listed payload.

## Dependencies
Depends on `@amdir@` substitution and standard Automake install/distribution machinery for `*_DATA` variables.

## Integration Points
`Automake::RuleDef` stores a `source` string for Automake-owned rules, and those source names plausibly map to the `.am` fragment inventory declared here. `Rule.pm` explicitly special-cases `/am/footer.am`, which ties this fragment list directly to runtime rule-definition logic.

## Risks
Because the file is a flat manifest, omissions or stale entries would silently change which internal fragments are shipped. Any rename of a fragment like `footer.am` or `lang-compile.am` must stay synchronized with runtime code that refers to fragment paths textually.

## Test/Build Signals
The manifest is itself the main build signal: it lists the internal fragment corpus that should exist in a built/distributed Automake installation. The absence of custom rules indicates packaging is delegated to outer make logic.
