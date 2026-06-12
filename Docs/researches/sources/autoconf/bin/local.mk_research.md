# Research: sources/autoconf/bin/local.mk

## Purpose

`bin/local.mk` defines how Autoconf’s installed command-line scripts are generated from their `.in` templates and how they participate in cleanup and tag generation. It is the command-layer fragment included by the top-level `Makefile.am`.

## Important APIs/Data Structures

The main data lists are `bin_SCRIPTS` and `EXTRA_DIST`, which enumerate installed scripts and their source templates. `MOSTLYCLEANFILES` tracks generated scripts and temporary files. The central API is the pattern-like explicit rule for `$(bin_SCRIPTS): Makefile`, which depends on the top-level `edit` substitution pipeline defined in `Makefile.am`. TAGS support is configured through `TAGS_DEPENDENCIES`, `WORD_REGEXP`, `ETAGS_PERL`, and `ETAGS_ARGS`.

## Control Flow

When any script in `bin_SCRIPTS` is requested, the rule removes stale outputs, ensures the target directory exists, decides whether the template should be read from the build tree or `$(srcdir)`, runs the shared `$(edit)` substitutions over the `.in` file, marks the temporary output executable, marks it read-only to discourage editing generated files, and atomically renames it into place. Explicit dependency lines tie each installed output to its corresponding `.in` template. For developer tooling, the fragment extends `ETAGS_ARGS` so `etags` indexes the Perl source templates.

## Dependencies

This fragment depends on Automake variables and the top-level `edit` `sed` command defined in `Makefile.am`. It also uses `MKDIR_P`, `chmod`, and `mv`. Because it rebuilds from `Makefile`, any change to configure substitutions such as `prefix`, `bindir`, `PERL`, or `M4` cascades into regenerated scripts.

## Integration Points

`bin/local.mk` is included from `Makefile.am` and consumes substitutions established there. The generated scripts become installed `bin_SCRIPTS` in Automake output and are also inputs to manpage extraction flows elsewhere in the tree. Its cleanup variables feed the top-level clean targets.

## Risks

The comments explicitly warn that the regeneration rule is subtle and should not be casually changed; incorrect source-path handling would break VPATH or in-tree builds. Marking generated files read-only prevents accidental edits, but any tooling expecting writable outputs must cope. Since the rule depends on `Makefile`, stale or incorrect substitutions can propagate uniformly into all generated commands.

## Test/Build Signals

Healthy builds produce executable, read-only scripts under `bin/` and remove them via `mostlyclean`. A simple signal is whether changing a substitution in `Makefile` forces script regeneration. TAGS generation also provides a maintenance signal that the expected `.in` Perl sources are still accounted for.
