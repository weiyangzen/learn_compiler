# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_raw.c

## Purpose
This file implements libarchive's minimal `raw` read format. Its job is not to parse a structured archive container, but to expose a non-empty input stream as a single synthetic regular-file entry named `data`. It exists as a low-confidence fallback format for consumers that want byte-stream access through the standard `archive_read` API.

## Important APIs/Data Structures
`archive_read_support_format_raw` is the registration entry point. It allocates `struct raw_info` and registers the format with bid, header, data, skip, and cleanup callbacks.

`struct raw_info` holds the entire runtime state:
- `offset`: current logical output offset in the synthetic file,
- `unconsumed`: number of bytes handed out by the previous `read_data` call but not yet consumed from the underlying reader,
- `end_of_file`: sticky EOF flag after the stream is exhausted or skipped.

The core callbacks are:
- `archive_read_format_raw_bid`,
- `archive_read_format_raw_read_header`,
- `archive_read_format_raw_read_data`,
- `archive_read_format_raw_read_data_skip`,
- `archive_read_format_raw_cleanup`.

## Control Flow
Registration begins in `archive_read_support_format_raw`, which checks libarchive magic/state, allocates `raw_info`, and registers the callbacks with `__archive_read_register_format`.

Bidding is intentionally weak. `archive_read_format_raw_bid` returns `1` only when no better format has bid above it and at least one byte can be read ahead. That makes `raw` a fallback for any non-empty stream while allowing real archive/container formats to win.

Header generation is synthetic. `archive_read_format_raw_read_header` returns `ARCHIVE_EOF` if the stream was already exhausted; otherwise it sets `archive_format` to `ARCHIVE_FORMAT_RAW`, names the format `"raw"`, creates a fake entry with pathname `data`, file type `AE_IFREG`, and mode `0644`, then delegates to `__archive_read_header` so upstream filters can still contribute metadata.

Data reads in `archive_read_format_raw_read_data` are simple but careful about libarchive's buffer contract. It first consumes any bytes returned on the previous call, then calls `__archive_read_ahead(a, 1, &avail)`. If bytes are available, it returns the entire immediately-available region, records its size in `unconsumed`, and advances the logical offset. If `avail == 0`, it marks EOF and returns `ARCHIVE_EOF`. If `avail < 0`, it propagates the error code from the underlying reader.

Skipping in `archive_read_format_raw_read_data_skip` just consumes the previously handed-out bytes, marks EOF, and returns success. Cleanup frees the `raw_info` allocation and clears `a->format->data`.

## Dependencies
This file depends only on the standard libarchive read infrastructure: `archive.h`, `archive_entry.h`, `archive_private.h`, and `archive_read_private.h`, plus optional libc headers for `errno`, `stdio`, and `stdlib`.

Its functional dependencies are narrow: `archive_check_magic`, `archive_set_error`, `__archive_read_register_format`, `__archive_read_ahead`, `__archive_read_consume`, `__archive_read_header`, and `archive_entry_set_*` helpers.

## Integration Points
The file integrates as a normal `archive_read` format plugin, but conceptually it is a fallback adapter from arbitrary byte stream to a single-entry archive abstraction. Callers using normal archive iteration APIs will see exactly one synthesized file entry if the input is non-empty.

`__archive_read_header` is the main downstream integration hook during header creation. It allows outer reader/filter layers to attach metadata even though this format itself does not parse any container-specific header.

Because the bid score is intentionally tiny, this module is meant to coexist with richer formats without preempting them. It only participates meaningfully when no stronger format succeeds.

## Risks
The largest semantic risk is misclassification: corrupted archives or unknown formats can fall through to `raw` and appear as a plain `data` file instead of surfacing a more specific format error. The weak bid reduces that risk but does not remove it.

There is no structural validation beyond “stream is non-empty”. That is by design, but it means callers must not treat a successful `raw` open as evidence that the input was intended to be raw data.

The implementation is intentionally simple and state-light, so operational risk is low. The primary correctness edge is respecting the `unconsumed` contract so bytes returned from the previous chunk are consumed exactly once.

## Test/Build Signals
Build signals are minimal: there are no optional compression/hash backends and no format-specific feature toggles. The file should compile anywhere the core `archive_read` internals are available.

Useful in-file test signals include:
- bid behavior for empty vs non-empty streams,
- losing to any stronger competing format bid,
- synthetic header properties (`data`, regular file, `0644`, `ARCHIVE_FORMAT_RAW`),
- chunked read behavior and offset progression,
- EOF behavior after stream exhaustion or explicit skip,
- cleanup of allocated `raw_info`.

Because the file is so small, its return codes and state transitions cover nearly all of its behavior; targeted unit tests around bidding, one-entry enumeration, and repeated data reads would exercise most of the implementation.
