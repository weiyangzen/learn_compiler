# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_private.h

## Purpose
This internal header defines the core object model for libarchive's read side: filter bidders, instantiated filters, client callback state, format descriptors, extraction helpers, and the top-level `archive_read` object. It is the contract that lets disparate source files participate in one reader pipeline.

## Important APIs/data structures
- `struct archive_read_filter_bidder_vtable` defines the probe/init/free lifecycle for filter implementations.
- `struct archive_read_filter_bidder` stores bidder-local configuration, public name, and its vtable.
- `struct archive_read_filter_vtable` defines per-filter `read`, `close`, and optional `read_header` behavior.
- `struct archive_read_filter` represents a live filter in the chain, including upstream linkage, callback state, buffering fields, skip/seek capability flags, and fatal/EOF bookkeeping.
- `struct archive_read_client` models the user-supplied data source callbacks plus dataset-switching state.
- `struct archive_read` aggregates the archive base object, current entry, skip-file metadata, registered bidders and formats, active filter/format, extraction helper, and passphrase machinery.
- Internal entry points like `__archive_read_register_bidder`, `__archive_read_register_format`, `__archive_read_filter_ahead`, `__archive_read_filter_consume`, `__archive_read_program`, and `__archive_read_free_filters` are the main coordination APIs other source files call.

## Control flow
1. A public `archive_read_*` API constructs or mutates a `struct archive_read`.
2. Source adapters populate `archive_read_client` callbacks and invoke the open path.
3. Registered filter bidders inspect the current top filter and compete through `bid()`; the winner gets a new `archive_read_filter` and runs `init()`.
4. Once no filter bids nonzero, registered formats perform a similar bid/activation cycle through `archive_format_descriptor`.
5. Data reads, header extraction, passphrase iteration, and optional extraction helpers all execute through the shared state captured in `struct archive_read`.

## Dependencies
- Internal-only guardrails require `__LIBARCHIVE_BUILD` or `__LIBARCHIVE_TEST`.
- The header depends on `archive.h`, `archive_string.h`, and `archive_private.h`.
- Consumers of these declarations include essentially every `archive_read_*` source file in the libarchive read subsystem.

## Integration points
- Filter implementations such as gzip, xz, program, and uu readers conform to the bidder/filter vtables declared here.
- Format modules register into `formats[16]` using `__archive_read_register_format()`.
- Dataset switching and multi-source readers rely on `archive_read_client.dataset` and `archive_switch_callback`.
- Passphrase and extraction hooks connect the read core to encrypted formats and `archive_write_disk` extraction support.

## Risks
- Fixed-size bidder and format arrays (`16` each) bake in a hard registration ceiling.
- The filter/client structures are similar but not unified; the TODO comment acknowledges architectural duplication and future ABI pressure.
- Several flags are `char`-sized booleans and manual buffer bookkeeping fields, so misuse by implementers can corrupt pipeline state.
- The header is intentionally internal; any accidental external dependency would be brittle because ABI/API stability is not promised here.

## Test/build signals
- The compile-time `#error` for non-internal use is a clear build signal that this header should only appear in libarchive or test builds.
- This header exposes explicit seams for testing: passphrase iteration, program filters, ahead/consume helpers, and dataset switching.
- Structural coverage matters more than standalone unit tests here because the file is a declaration hub rather than executable logic.
