# Research: sources/automake/Makefile.am

## Purpose
This is the top-level Automake input makefile that defines distribution contents, generated-file substitution helpers, and inclusion points for the main subdirectory fragments.

## Important APIs/data structures
- Core variables: `EXTRA_DIST`, `CLEANFILES`, `DISTCLEANFILES`, `MAINTAINERCLEANFILES`, `TAGS_FILES`, and script/data install buckets.
- `do_subst` is the key substitution pipeline: a first `sed` pass expands selected placeholders, `config.status --file=-` performs the remaining substitutions, and a final `sed` restores an intentionally protected token.
- `generated_file_finalize` is a reusable post-processing macro that rejects leftover `@subst@` tokens and installs generated files read-only.

## Control flow
The file initializes empty accumulator variables, populates top-level distribution lists, defines substitution helpers, adds wrapper-script and `INSTALL` handling, and delegates most build logic through `include` directives for `bin`, `doc`, `lib`, `m4`, and `t`. It also adds maintainer cleanup for `.autom4te.cache` and suppresses Automake complaints about the missing generated `ChangeLog`.

## Dependencies
- Depends on `config.status` for late substitutions.
- Includes `bin/local.mk`, `doc/local.mk`, `lib/local.mk`, `lib/Automake/local.mk`, `lib/am/local.mk`, `m4/local.mk`, and `t/local.mk`.
- References shipped sources such as `bootstrap`, `GNUmakefile`, `PLANS`, maintainer scripts, and `contrib/` assets.

## Integration points
This file is the root of the generated `Makefile.in` and therefore the central aggregator for installation layout, dist tarball contents, generated wrapper scripts, and all subordinate make fragments. `bin/local.mk` in particular consumes the `do_subst` helper to build `automake` and `aclocal`.

## Risks
- `do_subst` contains a fragile two-stage hack to preserve `@am__isrc@`; accidental edits can trigger unwanted config substitutions inside generated scripts.
- `generated_file_finalize` intentionally fails on any unexpanded `@name@` token, so new generated files must avoid literal substitution-like text or explicitly bypass this helper.
- The build relies heavily on included fragments; a missing include silently removes a subsystem from the build graph.

## Test/build signals
- `INSTALL: lib/INSTALL` and the generated wrapper-script rules show expected regeneration paths.
- `maintainer-clean-local` removing `.autom4te.cache` is a maintainer hygiene signal.
- The included `t/local.mk` and subordinate fragments provide the actual build and test targets reachable from the generated top-level `Makefile`.
