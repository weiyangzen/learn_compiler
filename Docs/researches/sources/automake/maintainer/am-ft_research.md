# Research: sources/automake/maintainer/am-ft

## Purpose
`am-ft` automates remote testing of an Automake release tarball on another machine. It copies a built tarball to a remote host, unpacks it there, and runs either a custom maintainer test script or a default `configure && make check` sequence.

## Important APIs/Data Structures
- The only named helper is `fatal`, used for argument and environment validation.
- Key variables are `cmd`, `remote`, `interactive`, `maybe_sleep`, `tarball`, `distdir`, `env`, and `quoted_args`.
- `$HOME/.am-test/run`, `$HOME/.am-test/extra-aclocal`, `$HOME/.am-test/extra-bin`, and `$HOME/.am-test/extra-setup.sh` are implicit extension points on the remote host.

## Control Flow
- The script parses batch/interactive mode, optional remote command override, and an optional pre-SSH sleep used to avoid timestamp skew issues.
- It locates a single `automake*.tar.xz` tarball in the current directory and derives the distribution directory name from it.
- After copying the tarball with `scp`, it opens an SSH session, removes any old extracted tree, configures extra maintainer environment on the remote host, unpacks the tarball, and runs the test command.
- In interactive mode, failures drop the maintainer into an interactive shell on the remote system with `AM_TESTSUITE_FAILED=yes`.

## Dependencies
- Requires `bash` 4+, `scp`, `ssh`, `xz`, `tar`, `perl`, `rm`, `sed`, and optionally `sleep`.
- Assumes a remote shell environment capable of running the extracted package build.
- Depends on a previously built Automake tarball in the local current directory.

## Integration Points
- Used by Automake maintainers rather than by downstream package builds.
- `am-xft` delegates to this script after rebuilding and re-dist'ing the package locally.
- The remote extension directories under `.am-test` make it easy to layer extra tools or setup without editing the script.

## Risks
- It is intentionally operational and remote-destructive within `tmp/`; wrong remote targets or stale assumptions can remove the wrong unpacked tree.
- Quoting is careful but complex because arguments must be tunneled through SSH into a remote shell.
- Test reproducibility depends heavily on remote host configuration and optional `.am-test` overrides.

## Test/Build Signals
- Primary success signal is a passing remote `configure`/`make check` or custom run script.
- `set -e` and `set -x` make failures visible and abort immediately.
- Interactive failure mode is itself a debugging aid and should be considered part of the maintainer workflow contract.
