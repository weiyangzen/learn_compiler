# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-report

## Purpose
Prints human-readable information about the SVN revision associated with a `reghunt` identifier, including full log output, a ViewCVS URL, and a short summary line.

## Important APIs/Data Structures
Uses `${REG_IDS}` to fetch branch and revision, and `${REG_SRCDIR}/gcc` as the working checkout for `svn log`. Output combines verbose and quiet SVN log views plus a fixed diff URL pattern.

## Control Flow
The script validates the necessary environment, resolves branch and revision from the supplied ID, switches into the GCC source tree, clears locale variables, prints `svn log --revision $REV`, emits a web URL for the revision, and then prints the quiet summary with indentation.

## Dependencies
Requires the ID-mapping helper, a live SVN checkout, and `svn`.

## Integration Points
Commonly used as `REG_REPORT` from `reg-hunt` to give investigators context when the binary search finds the changing revision.

## Risks
It assumes GCC's old ViewCVS URL structure and an SVN checkout rooted at `${REG_SRCDIR}/gcc`. Locale-sensitive parsing is addressed by clearing `LANG` and `LC_ALL`, but other environment drift can still affect behavior.

## Test/Build Signals
No tests are present. Useful output is a full log block, a working revision URL, and a concise summary line for the chosen ID.
