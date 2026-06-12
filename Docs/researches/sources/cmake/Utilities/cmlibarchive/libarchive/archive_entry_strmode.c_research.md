# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_entry_strmode.c

## Purpose
This file formats an `archive_entry`'s file type, permission bits, and ACL marker into the traditional `ls -l` style mode string.

## Important APIs/Data Structures
The single exported function is `archive_entry_strmode(struct archive_entry *)`. It writes into the fixed-size `entry->strmode` buffer stored in the private entry struct.

## Control Flow
The function starts from a default template `?rwxrwxrwx ` and then patches it. It chooses the first character from the file type or, if file type is unknown but a hardlink exists, uses `h`. It clears permission characters according to a static permission-bit table, then applies setuid, setgid, and sticky-bit substitutions with lower- or upper-case `s`/`t` based on execute bits. If the entry has any ACL types, it places `+` in the trailing slot.

## Dependencies
It depends on `archive_entry.h` for getters and `archive_entry_private.h` for the destination buffer. It also uses standard mode constants from `<sys/stat.h>` when available.

## Integration Points
This is primarily a presentation helper for callers that want a human-readable mode string without reconstructing it themselves.

## Risks
The result buffer is embedded in the entry, so repeated calls overwrite the same storage. Unknown file types degrade to `?` unless the hardlink special case applies. The ACL indicator only reports presence of ACL data, not whether the ACL is trivial or semantically important.

## Test/Build Signals
Useful tests cover each file type prefix, setuid/setgid/sticky combinations, hardlink fallback when file type is absent, and ACL marker placement.
