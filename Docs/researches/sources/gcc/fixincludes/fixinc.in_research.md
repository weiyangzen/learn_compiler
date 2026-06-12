# Research: sources/gcc/fixincludes/fixinc.in

## Purpose
`sources/gcc/fixincludes/fixinc.in` is the shell-script template for the `fixincludes` driver. It orchestrates scanning one or more system include trees, recreates their directory structure in an output area, invokes the compiled `fixincl` transformer on header files, preserves necessary quoted includes, and cleans up unused directories and links. It is the top-level runtime coordinator for the header-fixing pass.

## Important APIs/Data Structures
- Primary runtime variables include `LIB` (output root), `ORIGDIR`, `FIXINCL`, `INPUTLIST`, `INPUT`, `LINKS`, `all_dirs`, `search_dirs`, `treetops`, `required`, `SRCDIR`, `DESTDIR`, and `MN_NAME_PAT`.
- Environment-derived configuration includes `VERBOSE`, `PWDCMD`, `DJDIR`, `MACRO_LIST`, and `target_canonical`.
- The script treats filesystem structure as its main data model: directory lists, symlink lists, tree-top source/destination pairs, and the triplet lists stored in `required` to copy quoted-include dependencies.
- External commands provide the operational API: `find`, `sed`, `tr`, `xargs`, `mkdir`, `ln`, `cp`, `egrep`, `chmod`, `sort`, `rmdir`, and the compiled `fixincl` executable.

## Control Flow
- Startup validates that an output directory argument was supplied, creates or sanity-checks that directory, normalizes `VERBOSE`, and determines the target triple from `Makefile` or `config.guess`.
- It computes `ORIGDIR`, locates the `fixincl` executable adjacent to the current working directory, canonicalizes `LIB` when needed, and detects whether the host filesystem supports symbolic links.
- Before scanning headers, it conditionally disables the `machine_name` fix for specific targets by emptying `MACRO_LIST`, then derives `MN_NAME_PAT` from the macro list when forbidden identifiers exist.
- The script determines the input include directories from remaining arguments or defaults to `/usr/include`.
- For each input directory, it canonicalizes the directory, then performs a bounded search for nested directories and directory symlinks. It stores discovered directories in `all_dirs` and symlink expansion roots in `search_dirs`.
- It recreates the discovered directory topology inside `LIB`, including a `root` subtree used to mirror symlinks that escape the original include tree.
- If symlinks are supported, it reconstructs directory symlinks in the output tree. Local links are reproduced relatively, self-links are preserved, and out-of-tree links are redirected into `LIB/root...` while extending `treetops` so the external target trees are also scanned and fixed.
- It then iterates over `treetops` as alternating source/destination pairs. For each pair, it marks `DESTDIR/DONE`, finds `.h` files, and pipes the normalized file list through `${FIXINCL}`. The transformer’s output is accumulated into the `required` triplet list describing additional quoted-include files that must be copied through unchanged.
- A second pass repeatedly processes `required`, copying any missing quoted-include headers into the fixed tree and recursively discovering further quoted includes inside those copied files.
- Cleanup removes `DONE` markers case-insensitively, prunes empty directories, and removes dangling symlinks when symlink support is enabled.

## Dependencies
- Assumes the presence of a compiled `fixincl` executable in the current working directory and that it understands the file list format emitted by the `find | sed` pipeline.
- Depends on a POSIX-like shell environment plus common Unix userland tools; several code comments document portability workarounds for specific historical systems.
- Consumes `MACRO_LIST` and the fixincludes metadata it represents, tying script behavior to generated artifacts outside this file.
- Uses `config.guess` and optionally `Makefile` as target-identification inputs.

## Integration Points
- This script is the bridge between the build-time generated fixer executable and the real system header trees being sanitized for GCC use.
- `MN_NAME_PAT` and `MACRO_LIST` feed the `machine_name` fix path implemented in `fixfixes.c` and related generated fix metadata.
- The `TARGET` policy chosen at configure/build time determines whether `fixincl` itself operates in one-process or two-process mode, but this driver script remains the outer orchestration layer in both cases.
- Output under `LIB` becomes the fixed include directory GCC searches ahead of or instead of raw system headers.

## Risks
- The script is intentionally portability-heavy and depends on subtle shell semantics; seemingly harmless modernization can break obscure host environments.
- Directory and symlink reconstruction is complex, especially for links escaping the original include tree. Errors there can duplicate too much input, miss headers, or create incorrect relative links.
- Several loops flatten structured state into whitespace-separated shell words. Paths containing problematic whitespace or unusual characters would be risky.
- The `required` propagation for quoted includes is conservative but not parser-accurate; it depends on `egrep` and simple `sed` extraction, so conditional includes or edge-case formatting may not be captured perfectly.

## Test/Build Signals
- The banner comments and usage line show this script is intended to run as `fixinc.sh output-dir input-dir`, with `/usr/include` as the fallback input.
- Successful runs should emit verbose progress such as “Fixing headers into ...”, create a mirrored fixed include tree, and end with `fixincludes is done`.
- The presence of `DONE` markers, later cleanup, and the recursive `required` copy pass are strong signals that the script is designed for whole-tree batch processing rather than per-file invocation.
