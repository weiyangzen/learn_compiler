# Research: sources/automake/maintainer/maint.mk

## Purpose
- Top-level maintainer make fragment that adds non-default release, coverage, fetch, manual publishing, and copyright-maintenance targets for Automake itself.

## Important APIs/Data Structures
- `gitlog_to_changelog_command`, `gitlog_to_changelog_options`, and the `ChangeLog` target for history-derived changelog generation.
- `check-coverage*` targets and `PERL_COVERAGE_DB` / `PERL_COVERAGE_FLAGS` for Perl coverage runs.
- `determine_release_type`, release regex variables, and `git-tag-release` / `git-upload-release` for guarded release publishing.
- `autodiffs`, `compare-autodiffs`, `announcement`, `fetch`, `web-manual`, and `update-copyright` maintainer workflows.

## Control Flow
- Defines variables and shell snippets first, then exposes phony targets that compose those snippets in guarded recipes.
- Most release-oriented targets validate version shape, repository cleanliness, and prerequisite files before mutating tags, tarballs, or remote state.
- Several targets create temporary directories or files, populate them through git/bootstrap/build steps, and then clean them explicitly.

## Dependencies
- GNU make, POSIX shell, Perl, git, wget, rsync, CVS, `cover`, and Automake build products such as `dist`, `configure`, and generated archives.
- Local helper scripts under `lib/`, especially `gitlog-to-changelog`, `gnupload`, `gendocs.sh`, and `update-copyright`.

## Integration Points
- Extends the top-level Automake build so maintainers can cut releases, publish manuals, refresh vendored support files, and regenerate metadata from the repository root.
- Assumes standard Automake variables like `srcdir`, `VERSION`, `DIST_ARCHIVES`, and silent-rule helpers are already defined by the main build system.

## Risks
- Heavy reliance on external network services and tools means targets can fail for environmental reasons unrelated to source correctness.
- Recipes mutate release tags, upload destinations, and vendored files; a mistaken `VERSION`, dirty tree, or stale credentials has direct repository impact.
- Several shell fragments are long and stateful, so subtle quoting or portability regressions would be hard to diagnose.

## Test/Build Signals
- Contains explicit self-check targets such as `check-coverage`, `print-release-type`, `autodiffs`, `fetch`, `web-manual`, and `announcement` generation.
- Failure messages are human-oriented and usually emitted before any destructive or remote action, which is a strong operational signal for maintainers.
