# Research: sources/automake/lib/local.mk

## Purpose
This Automake fragment defines which auxiliary library files from `sources/automake/lib/` are distributed and installed, and it adds checks to ensure executable helper scripts stay executable after installation.

## Important APIs/Data Structures
- `dist_pkgvdata_DATA` enumerates non-executable data files such as `COPYING`, `INSTALL`, and `texinfo.tex`.
- `dist_script_DATA` enumerates executable helper files such as `install-sh`, `missing`, `depcomp`, `py-compile`, `test-driver`, and `tap-driver.sh`.
- `install-data-hook` is a post-install hook that manually applies `chmod +x` to `dist_script_DATA`.
- `installcheck-local` and `installcheck-executable-scripts` provide an install verification path.

## Control Flow
- During distribution/install generation, Automake consumes the variable lists to package the auxiliary files.
- `install-data-hook` runs after normal data installation, strips the `%D%/` prefix with `sed`, and applies executable bits to installed script paths.
- `installcheck-local` invokes the executable-script checker, which reports any installed helper lacking execute permissions and exits nonzero if any are found.

## Dependencies
- Depends on Automake make-fragment semantics and variables such as `POST_INSTALL`, `DESTDIR`, `scriptdir`, and `pkgvdatadir`.
- Uses external shell tools `sed`, `chmod`, and `grep`.
- References the concrete helper scripts in `sources/automake/lib/`.

## Integration Points
- This file is the packaging manifest that ties the listed helper scripts into Automake's distribution and install flows.
- Downstream consumers of `automake --add-missing` depend on this manifest being accurate so the right files ship with the tool.
- Its checks complement the configure-time macros in `sources/automake/m4/` by ensuring the referenced auxiliary scripts are actually installed correctly.

## Risks
- Forgetting to list a helper here means it may not ship or install with Automake even if macros expect it.
- The file intentionally avoids `_SCRIPTS` because program transformation would be wrong; changing that policy would alter install names.
- Post-install chmod is shell-loop based, so path or variable mismatches can silently leave tools non-executable until installcheck catches them.

## Test/Build Signals
- `installcheck-local` is the explicit verification signal: it fails if any distributed helper script is not executable after installation.
- Packaging signals come from the `dist_*_DATA` lists, which determine whether the auxiliary files appear in tarballs and installs.
- The existence of `install-data-hook` indicates executability is treated as a build invariant for these files.
