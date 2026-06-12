# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/vli_size.c

## Purpose
Computes how many bytes a liblzma variable-length integer will occupy when encoded.

## Important APIs/Data Structures
- `lzma_vli_size()`: exported helper that returns an encoded byte count or `0` for out-of-range input.

## Control Flow
The implementation rejects values above `LZMA_VLI_MAX`, then repeatedly right-shifts by 7 until the value becomes zero, counting how many bytes were needed.

## Dependencies
Depends only on `common.h` for `lzma_vli`, limit constants, and assertions.

## Integration Points
Used by metadata encoders and size estimators that need to precompute encoded lengths without serializing the VLI itself.

## Risks
The API uses `0` as an invalid-value sentinel instead of an error code, so callers must treat zero as “not encodable” rather than “zero bytes”.

## Test/Build Signals
The function is deterministic and tiny; useful tests are boundary checks around transition points like `127`, `128`, and `LZMA_VLI_MAX`.
