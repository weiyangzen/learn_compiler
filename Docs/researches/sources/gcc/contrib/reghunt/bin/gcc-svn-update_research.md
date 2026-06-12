# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-update

## Purpose
Checks out or updates a GCC SVN working tree to the revision and branch associated with a regression-hunt identifier.

## Important APIs/Data Structures
Consumes `BUGID`, `REG_SRCDIR`, `REG_SVN_REPO`, and `${REG_IDS}`. Per-revision update logs are stored as `${REG_SRCDIR}/logs/${BUGID}/${REV}.log`, and the working tree lives at `${REG_SRCDIR}/gcc`.

## Control Flow
The script optionally performs cleanup, refuses to proceed if a `STOP` file exists, resolves revision and branch for the given ID, creates a log file, and either runs `svn update --revision ${REV}` in the existing checkout or `svn checkout` into a new tree. It finishes by running `contrib/gcc_update --touch`.

## Dependencies
Requires Bash, `svn`, a writable source directory, and the `gcc-svn-ids` helper. It also expects `contrib/gcc_update` inside the checked-out tree.

## Integration Points
Acts as the `REG_UPDATE` provider for patch-ID-based `reghunt` runs. Other scripts assume it leaves `${REG_SRCDIR}/gcc` at the exact revision under test.

## Risks
It mutates a shared working tree in place and aborts on update failures, so interrupted or mixed-use workspaces can be left inconsistent. The script is tightly coupled to GCC's historical SVN layout.

## Test/Build Signals
The revision-specific log file captures the exact `svn update` or `svn checkout` command and its output. Exit status communicates update success or failure to the search driver.
