# Research: sources/autoconf/lib/local.mk

## Purpose
This makefile fragment is the packaging and build manifest for Autoconf-related libraries under `lib/`. It declares which Perl modules, M4 macro libraries, Emacs support files, auxiliary scripts, and generated artifacts are distributed or built, and it wires those outputs to shared maintenance logic from other make fragments.

## Important APIs/data structures
- Build/check accumulators:
  - `ETAGS_ARGS += $(ETAGS_FOR_AUTOCONF)`
  - `TAGS_FILES`
  - `forbidden_patterns`
  - `forbidden_patterns_files`
  - `CLEANFILES`
- Distribution/install variables:
  - `dist_perllib_DATA`
  - `nodist_pkgdata_DATA`
  - `dist_lisp_LISP`
  - `dist_autoconflib_DATA`
  - `nodist_autoconflib_DATA`
  - `dist_m4sugarlib_DATA`
  - `nodist_m4sugarlib_DATA`
  - `dist_autotestlib_DATA`
  - `nodist_autotestlib_DATA`
  - `dist_buildaux_DATA`
- Concrete rules:
  - `lib/autom4te.cfg: $(srcdir)/lib/autom4te.in Makefile`
  - `lib/autoscan/autoscan.list: ...`
  - `install-data-hook-make-aux-scripts-executable`
- Directory variables like `perllibdir`, `autoconflibdir`, `m4sugarlibdir`, `autotestlibdir`, `autoscanlibdir`, and `buildauxdir` define installation layout under `$(pkgdatadir)`.

## Control flow
The file is mostly declarative, but a few rules drive generation. `check-local` depends on `check-forbidden-patterns`, inheriting the implementation from `freeze.mk` and applying it to the accumulated `forbidden_patterns_files`. `lib/autom4te.cfg` is regenerated from `lib/autom4te.in` plus `Makefile`, using `$(edit)` into a temporary file followed by `chmod a-w` and atomic rename.

`lib/autoscan/autoscan.list` has a two-step generation flow: it copies leading comments from `autoscan.pre`, then appends a sorted list built from the remaining entries plus `$(MY_AUTOM4TE) --cache '' -M -l autoconf-without-aclocal-m4 -t'AN_OUTPUT:...'`. Frozen macro outputs are not defined here with shell recipes; instead, the file attaches explicit dependencies such as `lib/autotest/autotest.m4f: $(autotest_m4f_dependencies)` and relies on the suffix rule from `freeze.mk` to do the actual transformation. During installation, `install-data-hook-make-aux-scripts-executable` restores executable bits on copied auxiliary scripts.

## Dependencies
- Consumes variables and rules from `sources/autoconf/lib/freeze.mk`, including `MY_AUTOM4TE`, `ETAGS_FOR_AUTOCONF`, `check-forbidden-patterns`, and the `*_m4f_dependencies` sets.
- Depends on Automake conventions for `dist_*`, `nodist_*`, hooks, and `CLEANFILES`.
- Uses shell utilities such as `rm`, `chmod`, `mv`, `sed`, `sort`, and `echo`.
- Depends on in-tree Autoconf components listed in its file manifests, including Perl modules under `lib/Autom4te`, M4 libraries under `lib/autoconf`, `lib/m4sugar`, `lib/autotest`, Emacs Lisp files, and build-aux scripts.

## Integration points
- This is the central inclusion point that ties together the files in this work item:
  - ships `lib/autotest/general.m4` and `lib/autotest/specific.m4`
  - ships `lib/emacs/autoconf-mode.el` and `lib/emacs/autotest-mode.el`
  - ships `lib/m4sugar/foreach.m4` and `lib/m4sugar/m4sh.m4`
  - consumes frozen-artifact dependency sets declared in `freeze.mk`
- It controls which artifacts are distributed versus generated, so downstream packaging and install behavior depend directly on its manifest entries.
- It also feeds editors and maintainer tooling by populating `TAGS_FILES` and forbidden-pattern scan targets.

## Risks
- The file manually curates long file lists. Missing a source file here can break distribution, installation, or rebuild propagation without failing immediately in development.
- Several generated outputs depend on `Makefile` to capture prefix changes. Removing those dependencies would create stale install-path substitutions.
- Hook-based executable restoration for auxiliary scripts is easy to overlook; packaging systems that bypass normal install hooks could end up with non-executable support scripts.
- Because frozen files depend on suffix rules from another fragment, debugging rebuild issues requires understanding both files together.

## Test/build signals
- `check-local: check-forbidden-patterns` is the explicit local validation gate.
- Generated outputs `lib/autom4te.cfg`, `lib/autoscan/autoscan.list`, and the various `.m4f` targets are direct build signals that this manifest is wired correctly.
- `CLEANFILES` entries indicate expected byproducts and help confirm intended generated-file lifecycle.
