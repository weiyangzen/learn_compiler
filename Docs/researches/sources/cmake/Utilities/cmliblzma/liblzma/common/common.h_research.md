# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/common.h

## Purpose
Defines liblzma’s core internal types, macros, visibility rules, stream/coder lifecycle helpers, and shared constants used across the whole library.

## Important APIs/Data Structures
- Visibility/export macros such as `LZMA_API`, `LZMA_SYMVER_API`, and `lzma_attr_visibility_hidden`.
- Core structs `lzma_filter_info`, `lzma_next_coder`, and `lzma_internal`.
- Lifecycle macros `LZMA_NEXT_CODER_INIT`, `lzma_next_coder_init`, and `lzma_next_strm_init`.
- Shared constants like `LZMA_MEMUSAGE_BASE`, `LZMA_SUPPORTED_FLAGS`, `LZMA_TIMED_OUT`, and `LZMA_INDEX_DETECTED`.

## Control Flow
The header itself has no runtime logic, but its macros define how every internal coder is initialized, replaced, and cleaned up. It also encodes the action-state model that `common.c` enforces through `lzma_internal.sequence`.

## Dependencies
Depends on `sysdefs.h`, `mythread.h`, and `tuklib_integer.h`, plus many compiler/platform feature macros.

## Integration Points
Included throughout liblzma. It is the shared contract that ties together filters, stream wrappers, Block coders, and memory-limit querying.

## Risks
This header is structurally critical. Changes to function-pointer layouts, initialization macros, visibility annotations, or sequence enums can cascade into ABI problems or silent lifecycle bugs.

## Test/Build Signals
Strong build signals include Windows vs ELF visibility handling, symbol-version support on Linux, compiler attribute detection, likely/unlikely builtins, and reserved internal return codes used by specialized decoders.
