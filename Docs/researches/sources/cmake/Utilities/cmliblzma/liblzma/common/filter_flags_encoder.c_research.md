# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/filter_flags_encoder.c

## Purpose
Serializes an `lzma_filter` into the `.xz` Filter Flags wire format: filter ID VLI, property-size VLI, and property bytes.

## Important APIs/Data Structures
- `lzma_filter_flags_size()`: computes encoded length of a Filter Flags field.
- `lzma_filter_flags_encode()`: writes the field to an output buffer.

## Control Flow
Both helpers reject reserved filter IDs first. Size calculation obtains the property length through `lzma_properties_size()` and then adds the VLI lengths for the ID and property-size prefix. Encoding writes those two VLIs, checks that the property region fits, delegates the actual property serialization to `lzma_properties_encode()`, and advances the output position.

## Dependencies
Depends on `filter_encoder.h`, VLI encode/size helpers, and the property helpers in `filter_encoder.c`.

## Integration Points
This file is paired with `filter_flags_decoder.c` and is part of Block Header and filter-description serialization paths.

## Risks
Errors split between programmer misuse and unsupported codecs: reserved IDs are `LZMA_PROG_ERROR`, while property-size computation can report option or support problems. Callers must provide enough output space for both prefixes and the property payload.

## Test/Build Signals
The code is straightforward; build behavior mostly follows whatever filters are compiled into `filter_encoder.c`.
