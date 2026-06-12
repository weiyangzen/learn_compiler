# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_time.c

## Purpose
This file centralizes timestamp conversions between Unix time, DOS date/time encoding, NTFS 100-nanosecond ticks, and on Windows raw `FILETIME` values. It lets archive readers and writers normalize filesystem/archive timestamps into libarchive’s internal time representation.

## Important APIs/Data Structures
- `FILETIME_to_ntfs(const FILETIME* filetime)` is a Windows-only helper that packs a `FILETIME` pair into a 64-bit NTFS tick count.
- `dos_to_unix(uint32_t dos_time)` converts packed DOS date/time into Unix seconds.
- `unix_to_dos(int64_t unix_time)` converts Unix seconds into DOS date/time with range clamping.
- `ntfs_to_unix(uint64_t ntfs, int64_t* secs, uint32_t* nsecs)` converts NTFS ticks into Unix seconds and nanoseconds.
- `unix_to_ntfs(int64_t secs, uint32_t nsecs)` converts Unix seconds/nanoseconds back into NTFS ticks.
- Internal constants define NTFS epoch offset/tick scale and valid DOS timestamp bounds.

## Control Flow
Each conversion is mostly straight-line math with targeted edge handling. DOS decoding unpacks bitfields into a `struct tm`, then calls `mktime`; if conversion fails, it returns `INT32_MAX` as a sentinel. DOS encoding first narrows `int64_t` to `time_t` safely, uses thread-safe `localtime_s`/`localtime_r` when available, then packs fields into DOS layout and clamps outside-range years to `DOS_MIN_TIME` or `DOS_MAX_TIME`. NTFS decoding subtracts the NTFS epoch bias and splits into quotient/remainder using either unsigned arithmetic or signed `lldiv`, depending on whether the raw value exceeds `INT64_MAX`. NTFS encoding rejects pre-epoch-underflow values with `0`, saturates multiplication/addition overflow to `UINT64_MAX`, and otherwise emits tick counts.

## Dependencies
- Includes `archive_private.h` and `archive_time_private.h` for internal declarations and macros such as `ARCHIVE_LITERAL_ULL`.
- Uses standard `mktime`, `localtime[_r|_s]`, `lldiv`, `struct tm`, and integer limit macros.
- On native Windows, depends on `<winnt.h>` for `FILETIME` and `ULARGE_INTEGER`.

## Integration Points
- `archive_windows.c` uses `FILETIME_to_ntfs` and `ntfs_to_unix` when synthesizing POSIX-like `stat` data from Win32 file metadata.
- Archive format handlers that read/write DOS or NTFS timestamps depend on these routines rather than reimplementing conversions.
- The matching declarations live in `archive_time_private.h`, making this a shared internal utility layer.

## Risks
- DOS conversions use local time APIs, so behavior depends on host timezone/DST rules rather than being purely timezone-agnostic.
- `dos_to_unix` collapses `mktime` failure to `INT32_MAX`, which can hide the original cause and may be indistinguishable from a valid upper-bound-era timestamp in some consumers.
- Saturation behavior in `unix_to_ntfs` protects overflow but can silently produce sentinel extrema if callers do not validate inputs.

## Test/Build Signals
- The code is recent and self-contained, which makes direct unit tests around round-trips and boundary dates valuable.
- Compile-time branches cover Windows vs non-Windows and `localtime` API variants, so cross-platform build coverage matters.
- The explicit min/max constants and overflow guards are strong signals that regression tests should target epoch boundaries and large values.
