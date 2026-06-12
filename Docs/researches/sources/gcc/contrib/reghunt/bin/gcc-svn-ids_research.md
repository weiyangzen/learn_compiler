# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-ids

## Purpose
Translates between `reghunt`'s synthetic patch-list index and fields from the underlying SVN changeset list such as revision, date, author, and branch.

## Important APIs/Data Structures
The key input is `${REG_CHANGESET_LIST}`, whose rows are pipe-delimited as `index|rev|author|date|branch`. Options `-f` and `-t` choose source and destination fields.

## Control Flow
After validating the changeset list and parsing options, the script selects the matching line by index or revision using `awk`, extracts the requested target field, and prints it. Missing entries or unrecognized kinds produce `error` output and a nonzero exit.

## Dependencies
Requires shell, `awk`, and a prebuilt change-set list in the expected format.

## Integration Points
This is a foundational lookup helper for the whole SVN-based `reghunt` stack: update, reporting, failure caching, and patch-list generation all depend on it.

## Risks
The script assumes exact field positions and no embedded pipe characters. Error handling is string-based and prints `"error"` to stdout, so callers must be careful not to treat that as valid data.

## Test/Build Signals
No tests are present. Reliable behavior is indicated by correct one-line translations for known list entries.
