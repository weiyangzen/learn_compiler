# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/stream_flags_common.h

## Purpose
Defines the tiny shared contract for stream-flag coding: flag-field width, exported magic arrays, and the inline backward-size validator used by both encoders and decoders.

## Important APIs/Data Structures
- `LZMA_STREAM_FLAGS_SIZE`: the serialized size of the flag field.
- `lzma_header_magic` / `lzma_footer_magic`: external byte arrays for Stream framing.
- `is_backward_size_valid()`: inline validation for the footer’s Backward Size field.

## Control Flow
There is no standalone runtime state machine here. The only executable logic is `is_backward_size_valid()`, which checks the documented minimum, maximum, and 4-byte alignment constraints for `lzma_stream_flags.backward_size`.

## Dependencies
Includes `common.h` for the `lzma_stream_flags` definition and format constants such as `LZMA_BACKWARD_SIZE_MIN`, `LZMA_BACKWARD_SIZE_MAX`, and `LZMA_VLI_UNKNOWN`.

## Integration Points
Included by `stream_flags_common.c`, `stream_flags_decoder.c`, and `stream_flags_encoder.c`. The inline validator is the shared policy point for whether a footer’s Index size is serializable.

## Risks
Because it is a header, any semantic change here fans out to all stream-header/footer logic. The inline validator encodes format assumptions centrally, so a mismatch with the `.xz` spec would propagate widely.

## Test/Build Signals
This header’s main signal is compile-time reuse across the stream-flag units. No direct tests live here; verification comes from header/footer round-trip and corruption tests elsewhere in liblzma.
