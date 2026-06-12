# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-update-fix

## Purpose
Performs the normal SVN update for a regression-hunt identifier and then conditionally applies a revision-specific local fix patch if one is registered.

## Important APIs/Data Structures
It shares the same update/logging machinery as `gcc-svn-update` and additionally looks for `${REG_PATCHES}/${REV}.fix` after updating. `patch --dry-run` is used to detect whether that fix is already applied.

## Control Flow
The script updates or checks out the tree to the requested revision, runs `contrib/gcc_update --touch`, then probes for a `.fix` patch named after the revision. If the patch exists and dry-run application succeeds, it applies the patch in the source tree.

## Dependencies
Requires the same SVN infrastructure as `gcc-svn-update`, plus `patch` and a directory of local fix patches.

## Integration Points
Useful for hunts across history ranges where some revisions need out-of-tree adjustments just to build, allowing the binary search to continue rather than failing at known infrastructure breakpoints.

## Risks
Applying local fixups means the tested tree is no longer a pure historical revision, so results can reflect the fix patch as well as the target revision. Patch naming and dry-run logic are convention-based and easy to mismanage.

## Test/Build Signals
The update log records both source update and optional fix application messages. Successful dry-run and patch application are the observable indicators that a fix path was taken.
