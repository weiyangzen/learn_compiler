# Research: sources/automake/bin/local.mk

## Purpose
This make fragment defines how the `automake` and `aclocal` scripts are generated, versioned, installed, and cleaned.

## Important APIs/data structures
- Primary variables: `bin_SCRIPTS`, `nodist_noinst_SCRIPTS`, `AUTOMAKESOURCES`, `automake_in`, `aclocal_in`, `automake_script`, and `aclocal_script`.
- Key hook targets are `install-exec-hook` and `uninstall-hook`, which synthesize versioned command names using `$(transform)` and `$(APIVERSION)`.
- The main build rule uses the top-level `do_subst` helper from `Makefile.am`.

## Control flow
The fragment declares installed scripts and versioned symlink-like wrappers, records generated artifacts in `CLEANFILES`, and provides pattern rules that regenerate `bin/automake` and `bin/aclocal` from their `.in` templates whenever `Makefile` changes. After generation, separate targets create `aclocal-$(APIVERSION)` and `automake-$(APIVERSION)` via `$(LN)`. Install and uninstall hooks mirror that versioned name creation under `$(bindir)`.

## Dependencies
- Depends on `Makefile` substitutions, `$(MKDIR_P)`, `$(LN)`, and the top-level `do_subst` definition.
- Uses `automake.in` and `aclocal.in` as inputs.
- Integrates with Automake's install/uninstall hooks from the generated makefile.

## Integration points
This fragment is the concrete producer for the user-facing `automake` and `aclocal` executables. `bootstrap` and `configure.ac` both assume these scripts can be created locally and versioned consistently with `APIVERSION`.

## Risks
- The fragment intentionally skips `generated_file_finalize` because `automake.in` still contains legitimate literal `@substitution@` text in comments; switching helpers would cause false failures.
- Versioned link generation depends on `$(transform)` only affecting basenames as expected.
- Incorrect clean/install hook behavior would leave stale versioned commands in the build or install tree.

## Test/build signals
- Successful generation of `bin/automake`, `bin/aclocal`, and their `-$(APIVERSION)` companions is the direct build signal.
- Install and uninstall correctness is signaled by creation and removal of versioned command names in `$(bindir)`.
