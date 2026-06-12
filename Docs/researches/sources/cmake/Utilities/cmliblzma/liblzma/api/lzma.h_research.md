# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma.h

## Purpose
This is the public umbrella header for liblzma. It establishes the basic portability contract for applications, defines import/calling-convention macros, and includes the full public API surface for versioning, streams, filters, containers, index handling, and hardware helpers.

## Important APIs/data structures
The central exported macros are `LZMA_API_IMPORT`, `LZMA_API_CALL`, `LZMA_API(type)`, and `lzma_nothrow`. The header also exposes compiler-attribute helpers such as `lzma_attr_pure`, `lzma_attr_const`, and `lzma_attr_warn_unused_result`. It then pulls in the public subheaders: `version.h`, `base.h`, `vli.h`, `check.h`, `filter.h`, `bcj.h`, `delta.h`, `lzma12.h`, `container.h`, `stream_flags.h`, `block.h`, `index.h`, `index_hash.h`, and `hardware.h`.

## Control flow
There is no runtime logic. The file’s behavior is compile-time: it conditionally includes standard headers unless `LZMA_MANUAL_HEADERS` is set, patches missing integer macros on older toolchains, defines symbol visibility/calling convention rules, enters `extern "C"` for C++, sets `LZMA_H_INTERNAL`, and then includes the rest of the API.

## Dependencies
It depends on standard integer and size headers, plus every listed public liblzma API header. The MSVC compatibility branch also depends on older Windows compiler conventions.

## Integration points
Every public consumer of liblzma is expected to include this file instead of individual subheaders. The `LZMA_H_INTERNAL` define is the gate that allows nested headers like `base.h` and `filter.h` to reject direct inclusion.

## Risks
Header-order portability is a key concern. If integer macros or calling conventions are wrong, the ABI can break across application/library boundaries. Old MSVC support is explicitly fragile around mixed runtimes and allocator ownership.

## Test/build signals
The strongest signals are successful compilation from C and C++ consumers and correct symbol import behavior on Windows. Because this file defines the include model for the whole API, packaging and ABI checks matter as much as unit tests.
