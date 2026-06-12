# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/container.h

## Purpose
This header provides the high-level file-format APIs for `.xz`, legacy `.lzma`, `.lz`/lzip, and MicroLZMA. It is the main entry point for initializing stream encoders/decoders and for one-shot container encode/decode operations.

## Important APIs/data structures
Core configuration includes preset macros `LZMA_PRESET_DEFAULT`, `LZMA_PRESET_LEVEL_MASK`, and `LZMA_PRESET_EXTREME`, plus the multithread options struct `lzma_mt`. Major functions cover easy encoding, stream encoding, multithreaded encoding/decoding, alone/lzip/auto decoders, single-call stream buffer encode/decode, and MicroLZMA helpers. Decoder flags are `LZMA_TELL_NO_CHECK`, `LZMA_TELL_UNSUPPORTED_CHECK`, `LZMA_TELL_ANY_CHECK`, `LZMA_IGNORE_CHECK`, `LZMA_CONCATENATED`, and `LZMA_FAIL_FAST`.

## Control flow
Typical usage is: initialize `lzma_stream`, call a container initializer, loop `lzma_code`, and finish with `lzma_end`. One-shot helpers bypass the stream loop. Multithreaded flows route through `lzma_mt`; auto-decoding dispatches internally among `.xz`, `.lzma`, and `.lz` once enough input identifies the format.

## Dependencies
This file builds on `base.h` stream mechanics, `filter.h` chains, `check.h` integrity IDs, and `lzma12.h` presets/options. Some semantics also depend on Block metadata from `block.h`.

## Integration points
This header is the highest-level consumer-facing layer: it ties together filter chains, checks, block sizing, memory limits, and decoder warning paths. `lzma_get_check` from `check.h` is specifically referenced by `LZMA_TELL_ANY_CHECK`.

## Risks
Behavior varies by flags, format, and threading mode. Concatenation rules differ between `.xz`, `.lz`, and `.lzma`; fail-fast changes output/error timing; and some paths require exact sizes or memlimits. Misusing action semantics with concatenated decoding or threaded decoding can produce confusing failure modes.

## Test/build signals
Key signals are round-trips for each container type, memory-limit behavior, decoder flag coverage, multithread fallback behavior, and exact handling of concatenated members and unsupported checks. The documentation also embeds version-sensitive compatibility notes worth preserving.
