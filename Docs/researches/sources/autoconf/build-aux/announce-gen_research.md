# Research: sources/autoconf/build-aux/announce-gen

## Purpose

`announce-gen` generates a release announcement email for a GNU package from tarballs, Git metadata, NEWS files, signatures, and optional tool-version metadata. In the Autoconf tree it supports the maintainer release flow configured from `cfg.mk` and shared maintainer rules.

## Important APIs/Data Structures

The main data structures are `%valid_release_types`, `@archive_suffixes`, and the option-backed scalars for release metadata such as `release_type`, `package_name`, `prev_version`, `curr_version`, `gpg_key_id`, `@url_dir_list`, and `@news_file`. Important subroutines are `usage`, `sizes`, `print_locations`, `digest_file_base64_wrap`, `print_checksums`, `print_news_deltas`, `print_changelog_deltas`, `get_tool_versions`, `readable_interval0`, and `readable_interval`. The script also uses Git-derived counts like commit totals, contributor counts, release dates, and shortlogs to synthesize the announcement body.

## Control Flow

The script runs in Perl through a shell/perl dual-mode prologue. It parses options with `Getopt::Long`, validates required release metadata, and enforces consistency between `--bootstrap-tools` and `--gnulib-version`. It locates candidate release archives for `<package>-<version>` using the known suffix list, computes human-readable sizes, and starts printing the mail body, including optional mail headers. It queries Git for contributor counts, shortlog names, release-tag commit hashes, and time elapsed since the previous version. It then prints download locations, optionally prints checksums and GPG fingerprint help, prints repository/tag references, emits tool versions for bootstrap tools, extracts the relevant NEWS section for the release, and for non-stable releases may append CVS-based ChangeLog deltas.

## Dependencies

The script depends on Perl modules `Getopt::Long`, `POSIX`, `Digest::file`, and `File::Find`. External tools include `du`, `git`, `gpg`, `wget` in the generated guidance, `cvs` for legacy ChangeLog extraction, and any tools named in `--bootstrap-tools` whose `--version` output it inspects. It also depends on release tarballs existing in the current directory and on source NEWS files under `srcdir`.

## Integration Points

`announce-gen` is called by higher-level maintainer release targets rather than by the normal build. It integrates with Git tags, generated tarballs, GPG signing keys, and package NEWS files. `cfg.mk` supplies announcement mailing lists and release-type-specific addresses consumed by maintainer rules that ultimately feed this script.

## Risks

The script assumes a release layout and tag naming convention compatible with `v<version>` tags and `<package>-<version>.<suffix>` archives. Missing tarballs, malformed NEWS section headings, absent Git tags, or unexpected `tool --version` output are fatal. The optional ChangeLog delta logic still depends on CVS-era conventions and may be irrelevant or fragile in modern repositories. It also emits literal “FIXME: put comments here”, so maintainers must still curate the final message.

## Test/Build Signals

Key signals are whether the expected tarballs are discovered, whether checksum generation succeeds, whether GPG fingerprints can be retrieved, and whether Git tag lookups for `v<prev>` and `v<curr>` succeed. NEWS extraction failing for either release boundary is a strong release-readiness signal. For non-stable releases, successful or warning-only `cvs -n diff` behavior is another maintainer-time health check.
