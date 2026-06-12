# Research: sources/automake/lib/gnupload

## Purpose
`gnupload` signs release artifacts and uploads, deletes, or symlinks them at GNU-related destinations. It automates the maintainer-side publish step for tarballs and signatures.

## Important APIs/Data Structures
- Key shell functions are `mkdirective`, `mksymlink`, and `upload`.
- State variables include `GPG`, `conffile`, `to`, `dry_run`, `replace`, `symlink_files`, `delete_files`, `delete_symlinks`, `collect_var`, and `dbg`.
- Destination syntax is part of the tool API: GNU FTP-style hosts, Savannah, `download.gnu.org.ua`, and generic `[user@]host:DIR` targets are recognized.
- `.gnuploadrc` acts as a prepend-only configuration source whose lines are inserted ahead of the real command line.

## Control Flow
- Startup picks a usable GPG binary, preferring `gpg2` when `gpg-agent` is v2 but `gpg` is v1.
- Optional config is loaded from `.gnuploadrc`, then arguments are parsed sequentially so commands and options can interleave.
- The script validates destinations and file lists, builds upload/delete/symlink directives, signs inputs, and dispatches per-destination transfers.
- `dry_run` short-circuits side effects but still prints the constructed actions and directive content.

## Dependencies
- External tools include `gpg-agent`, `gpg` or `gpg2`, `grep`, `sed`, `cp`, `rm`, `scp`, `sftp`, `ftp`, `tar`, and `xz`.
- It expects a functioning GnuPG environment and often `GPG_TTY` for interactive passphrase entry.
- Some destination modes rely on remote GNU infrastructure conventions around directive files.

## Integration Points
- Distributed by `sources/automake/lib/local.mk` as an executable helper.
- Used in release engineering rather than generated make rules.
- Can consume `.gnuploadrc` from the maintainer's current directory, allowing project-specific default destinations and signing identities.

## Risks
- The tool performs real publish and delete operations; incorrect destination strings or symlink regexes can damage release directories.
- Behavior differs by destination type, so testing a path with `--dry-run` is important before real uploads.
- Security depends on the correctness of the local GPG setup and trust in config-file contents.

## Test/Build Signals
- The main execution signals are successful signing and remote transfer completion, or printed dry-run directives.
- Error handling is strict because the script runs with `set -e`; unexpected transfer/signing failures abort the workflow.
- Build integration is limited to packaging/distribution through `lib/local.mk`.
