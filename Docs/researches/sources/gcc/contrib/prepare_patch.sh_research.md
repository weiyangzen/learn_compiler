# Research: sources/gcc/contrib/prepare_patch.sh

## Purpose
Creates a patch file formatted for `patch_tester.sh`, including metadata lines for recipient email, SVN branch/revision, configure flags, make flags, check flags, and the actual `svn diff`.

## Important APIs/Data Structures
The patch file itself is the main data structure: a timestamped filename under the patches directory with header lines like `email:`, `branch:`, `revision:`, `configure:`, `make:`, and `check:` followed by a blank line and the diff payload.

## Control Flow
After resolving the source and patch directories, the script interactively prompts the user for patch name, report email, branch, revision, and build/test options. It writes each answer into the patch file, then appends `svn diff` output and prints a reminder to add ChangeLog text and GPG-sign the result.

## Dependencies
Requires `svn`, `tee`, shell I/O, and a GCC source directory that contains `config.guess`. It assumes an SVN checkout and UTC `date`.

## Integration Points
This is the producer-side companion to `patch_tester.sh`. It standardizes the metadata fields that the automated tester later reads to decide what source tree to check out and how to configure/build/test it.

## Risks
The workflow is entirely interactive and trusts user-entered shell options, which later flow into `eval` in the tester. It is also bound to the obsolete SVN-era infrastructure.

## Test/Build Signals
No automated tests are included. A valid output patch is indirectly validated when `patch_tester.sh` can parse the headers, apply the diff, and execute the requested build/test commands.
