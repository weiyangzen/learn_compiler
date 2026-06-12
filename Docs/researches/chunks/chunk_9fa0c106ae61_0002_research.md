# Chunk Research: chunk_9fa0c106ae61_0002

Source path: `sources/newlib-cygwin/winsup/cygwin/devices.cc`
Line range: 12128-15153

## Scope

This chunk is the tail of Cygwin's device-name registry implementation. It starts in the middle of the generated `KR_find_keyword` decision tree and finishes the source file with disk-device parsing helpers and `device::parse` overloads.

The visible code has two distinct roles:

- A generated lookup tail that maps selected literal `/dev/...` names to `_device` entries in `dev_storage` by returning `dev_storage + <index>`, or returns `NULL` when the literal does not match.
- Runtime helpers that handle dynamic `/dev/sd*` disk names without adding thousands of static `dev_storage` and keyword-matcher entries.

The chunk does not define `dev_storage` itself, `_device`, `device`, `fs_dev`, `exists_ntdev`, major-number constants, or the start of `KR_find_keyword`; those are cross-chunk dependencies.

## APIs

Visible callable or externally referenced symbols:

- `const _device *dev_storage_end`: points one past the static `dev_storage` table and is used as an iteration sentinel for major/minor reverse lookup.
- `static void conv_dp_to_mm(int drive, int part, _major_t &major, _minor_t &minor)`: converts a zero-based disk number and partition number into Cygwin block-device major/minor numbers.
- `void device::parse(const char *s)`: parses a POSIX device path string into the current `device` object. Static device names go through `KR_find_keyword`; dynamic `/dev/sd*` names are parsed and verified against NT native devices.
- `void device::init()`: currently a no-op placeholder.
- `void device::parse(_major_t major, _minor_t minor)`: reverse maps a major/minor pair to a static `_device` table entry if present, otherwise preserves the raw `FHDEV(major, minor)` value.
- `void device::parse(dev_t dev)`: convenience overload that extracts `_major(dev)` and `_minor(dev)`.
- `void device::parsedisk(int drive, int part)`: constructs a `/dev/sd...` display name and assigns matching major/minor fields.

Visible generated keyword entries include:

- `/dev/ttyS10` through `/dev/ttyS39` in the length-11 branch, plus `/dev/ttyS100` through `/dev/ttyS127` in the length-12 branch.
- `/dev/cons10` through `/dev/cons39`, plus `/dev/cons100` through `/dev/cons127`.
- `/dev/pty100` through `/dev/pty127`.
- `/dev/nst100` through `/dev/nst127`.
- `/dev/windows`, `/dev/urandom`, `/dev/console`, and `/dev/clipboard`.

The lookup API is indirect: callers use `KR_find_keyword(s, len)` through `device::parse(const char *)`, not the table offsets directly.

## Control Flow

The generated matcher is a nested switch/compare tree. The enclosing `KR_find_keyword` function is not fully visible in this chunk, but the visible tail follows a repeated pattern:

1. Switch on string length, then selected characters such as `KR_keyword[5]`, `KR_keyword[10]`, and `KR_keyword[11]`.
2. Validate the full literal with `strncmp(KR_keyword, "...", expected_len) == 0`.
3. Return the corresponding `dev_storage` entry when matched.
4. Return `NULL` for a failed literal check or default branch.

The lack of `break` statements is intentional because every case returns. The chunk begins inside one such case, so the opening switches and some preceding cases are outside the requested range.

`conv_dp_to_mm` converts disk and partition numbers by first treating partitions `>= 16` as high-partition devices. Those use `DEV_SD_HIGHPART_START + drive / 5`, reduce `drive` modulo 5, and compute `minor = (part - 16) + 48 * drive`. Lower partitions select one of `DEV_SD_MAJOR` through `DEV_SD7_MAJOR` based on disk-number bands and compute `minor = part + drive * 16` after normalizing the drive within the selected major.

`device::parse(const char *s)` flows as:

1. Compute `len` with `strlen` and ask `KR_find_keyword(s, len)` for a static table entry.
2. If a static device is found, copy it into `*this` and return.
3. Otherwise, try the manual `/dev/sd*` parser. Reject paths that do not start with `/dev/sd` followed by a lowercase disk letter.
4. Decode one-letter and two-letter disk names. The visible rules support `/dev/sda` through `/dev/sddx`, with special handling for `/dev/sd[a-c][a-z]` and `/dev/sdd[a-x]`.
5. Decode an optional partition suffix. No suffix means partition 0; one or two decimal digits are allowed; the first digit cannot be `0`; values over 63 are rejected.
6. Format the NT native path as `\Device\Harddisk%u\Partition%u`, temporarily assign it with `native(buf, false)`, and call `exists_ntdev(*this)`.
7. If the NT device exists, populate the Cygwin name, major/minor, native name, existence callback, block-file mode, and flags, then return.
8. On any reject or nonexistent NT path, fall through to `no_disk` and copy `*fs_dev`.

`device::parse(_major_t, _minor_t)` builds a `dev_t` using `FHDEV`, clears `d.devn`, then scans from `dev_storage` to `dev_storage_end`. On a matching `d.devn`, it copies the whole table entry. If no entry is found, it stores the raw `FHDEV(major, minor)` value so the object still carries the requested device number.

`device::parsedisk(int drive, int part)` uses `conv_dp_to_mm`, builds a `/dev/sd` name in a fixed local buffer, emits a second letter for `drive >= 26`, appends a nonzero one- or two-digit partition number, terminates the string, and calls `name(buf, true)`.

## State And Data Effects

The generated lookup code is read-only with respect to runtime state. It returns pointers into the static `dev_storage` array.

The parsing helpers mutate the current `device` object:

- `device::parse(const char *)` either copies a static `_device`, synthesizes a block-device entry for an existing `/dev/sd*` disk/partition, or assigns the filesystem fallback `*fs_dev`.
- For synthesized disk devices, it sets `name`, `native`, `d.major`, `d.minor`, `exists_func`, `_mode`, `lives_in_dev`, and `dev_on_fs`.
- `device::parse(_major_t, _minor_t)` clears and then repopulates `d.devn`; it may replace the whole object with a static table entry.
- `device::parsedisk` updates `d.major`, `d.minor`, and the device name, but it does not verify existence or set the native NT path in this visible code.

External state is observed through `exists_ntdev(*this)`, which probes an NT object path after `native(buf, false)` has assigned it to the current object.

## Dependencies

This chunk depends on earlier declarations and definitions in `devices.cc` or included headers:

- `KR_find_keyword` signature and its generated opening branches.
- `dev_storage` table order and contents. All `dev_storage + N` offsets in the matcher assume the table layout is stable.
- `_device`, `device`, `dev_t`, `_major_t`, `_minor_t`, `FHDEV`, `_major`, `_minor`, `S_IFBLK`, and device major constants such as `DEV_SD_MAJOR`, `DEV_SD1_MAJOR`, and `DEV_SD_HIGHPART_START`.
- `fs_dev`, `exists_ntdev`, `__small_sprintf`, `stpcpy`, `strlen`, and `strncmp`.
- Member helpers and fields on `device`: `name`, `native`, `exists_func`, `_mode`, `lives_in_dev`, `dev_on_fs`, `d.major`, `d.minor`, and `d.devn`.

The dynamic disk path format depends on the Windows NT native naming convention encoded by `hd_pattern`, `\Device\Harddisk%u\Partition%u`.

## Risks And Invariants

- The generated matcher and `dev_storage` offsets are tightly coupled. Reordering the table without regenerating the matcher would return the wrong device metadata for valid names.
- The chunk starts inside a generated branch. Manual edits around the boundary risk breaking switch nesting or returning `NULL` for names whose earlier branch conditions are outside this chunk.
- `device::parse(const char *)` calls `strlen(s)` and indexes `s` through `pos`; callers must provide a valid NUL-terminated string.
- The `/dev/sd*` parser intentionally rejects leading-zero partitions, non-decimal suffixes, more than two partition digits, and partitions above 63. Any later expansion beyond 64 partitions would require changes here and in `conv_dp_to_mm`.
- `conv_dp_to_mm` notes that more than 128 disks can create duplicate `/dev/sddx` entries in `/proc/partitions`; the mapping is bounded by the visible `/dev/sddx` naming scheme.
- `parsedisk` uses `char buf[sizeof("/dev/sddx63")]`; it assumes callers pass drive and partition values within the same range handled by the parser. Larger values could overflow the naming assumptions even though the function itself does not validate them.
- The dynamic disk path is accepted only if `exists_ntdev` succeeds. This prevents nonexistent `/dev/sd*` names from becoming block devices, but it also makes parse results dependent on the host's current NT device namespace.
- Static reverse lookup by major/minor is linear over `dev_storage`; correctness depends on unique `d.devn` values for static entries. Dynamic `/dev/sd*` names are not in the static table and therefore cannot be recovered by this scan except as a raw `FHDEV` value.

## Unresolved Cross-Chunk References

- Lines 1-12127 contain the file includes, `exists_ntdev` helpers, `_device dev_storage[]`, `BRACK`, and most of the generated `KR_find_keyword` function. The first visible line of this chunk is mid-branch.
- The chunk manifest shows an earlier chunk for this same source file covering lines 1-12127; the merged report should reconcile static table entries with the offsets returned here.
- Definitions for the `device` class, `d` field layout, major-number constants, and fallback device pointers are outside this chunk.
- Consumers of `device::parse`, `device::parsedisk`, and reverse major/minor parsing are outside this file chunk; their expectations determine whether fallback to `fs_dev` or raw `FHDEV` is acceptable.
- The generated lookup tool or source list that produced `KR_find_keyword` is not visible here, so regeneration rules and ordering guarantees cannot be verified from this chunk alone.
