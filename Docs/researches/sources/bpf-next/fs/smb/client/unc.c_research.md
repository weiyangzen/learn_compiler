# Research: sources/bpf-next/fs/smb/client/unc.c

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/client/unc.c`
- Purpose: small UNC path parsing helpers that split `\\server\share\...` strings into hostname and sharename components.
- Important symbols/configuration: `extract_hostname()` strips leading backslashes, validates presence of a separator, allocates and returns the server part; `extract_sharename()` skips the initial `\\server\` prefix and `kstrdup`s the remaining share/path tail.
- Dependencies: kernel string helpers and slab allocation; exported behavior relies on callers freeing returned buffers and handling `ERR_PTR` failures.
- Integration role: utility code for mount/session setup or path normalization layers that need server/share extraction from UNC-style names.
- Risks: parsing is intentionally simple and assumes backslash delimiters only. `extract_sharename()` assumes the UNC starts with two backslashes and does less validation than `extract_hostname()`, so malformed inputs depend on the caller not passing garbage.
- Study notes: return convention is kernel-style pointer-or-error, not `NULL` on failure.
