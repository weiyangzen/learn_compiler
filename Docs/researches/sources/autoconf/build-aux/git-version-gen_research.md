# Research: sources/autoconf/build-aux/git-version-gen

## Purpose

`git-version-gen` computes a package version string from Git tags, `.tarball-version`, or Git archive substitution files. Autoconf uses it as the authoritative bridge between repository state and the `VERSION` substituted into generated files and release artifacts.

## Important APIs/Data Structures

The main inputs are `tarball_version_file`, optional `tag_sed_script`, `prefix` for tag names, and optional `fallback`. State variables `v`, `v_from_git`, and intermediate values such as `vprefix`, `vtag`, `commit_list`, and `numcommits` track where the version came from and how it is normalized. The script also recognizes companion files `.tarball-version` and `.tarball-version-git`.

## Control Flow

After handling `--help`, `--version`, `--prefix`, and `--fallback`, the script requires a tarball-version file path and optionally a tag-normalization sed script. It first prefers the tarball-only version file if present and non-empty. If that is unavailable, it checks whether Git metadata exists for the working directory and tries `git describe`, first with a matching prefix and then without, normalizing the tag text through the provided sed script. For older Git versions that omit the “commit count since tag”, it reconstructs that count with `git rev-list`. If Git is unavailable, it falls back to `UNKNOWN` or to an explicit fallback version. If the result is still `UNKNOWN`, it inspects the `-git` export-substitution file. Finally it rewrites `tag-commits-gsha` into `tag.commits-sha`, strips the leading prefix, appends `-modified` if Git says the tree differs from `HEAD`, and prints the version without a trailing newline.

## Dependencies

It depends on Git commands such as `git log`, `git describe`, `git rev-list`, `git update-index`, and `git diff-index`, plus shell utilities like `sed`, `expr`, `wc`, `head`, and `printf`. It also depends on repository conventions: tags normally start with `v`, and `.tarball-version-git` must be configured with Git’s `export-subst` if archive mode is desired.

## Integration Points

`GNUmakefile`, `Makefile.am`, and `bootstrap` all reference this script directly or describe contracts around `.tarball-version` and `.version`. It is therefore tightly integrated with configure-time version substitution, dist-tarball creation, and bootstrap metadata extraction.

## Risks

Version correctness depends on repository hygiene. A stray `.tarball-version` in a live checkout overrides Git-derived truth. Tag naming that does not match the expected prefix or normalization script can produce `UNKNOWN`. The script’s “modified” suffix logic is intentionally tied only to Git-derived versions, so tarball and fallback modes lose dirty-tree information. It also assumes `git describe` output formats from both older and newer Git versions and carries compatibility logic for both.

## Test/Build Signals

Expected signals are a plain version string on stdout, `UNKNOWN` when repository metadata is insufficient, and warnings when `.tarball-version` is damaged or `git rev-list` fails. Build integration can be checked by comparing script output with substituted `VERSION` in generated files and by verifying that modified working trees gain the `-modified` suffix when running from Git.
