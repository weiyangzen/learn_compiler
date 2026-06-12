# Research: sources/cmake/Utilities/cmliblzma/liblzma/check/crc64_small.c

## Purpose
Provides the compact-code CRC64 implementation for builds that value smaller binary size over maximum checksum throughput.

## Important APIs/Data Structures
- `static uint64_t crc64_table[256]` stores the byte transition table.
- `crc64_init()` generates the table from the ECMA-182 polynomial `0xC96C5795D7870F42`.
- `lzma_crc64(...)` exposes the public checksum API.

## Control Flow
Initialization occurs via constructor or `mythread_once` fallback. The exported function complements the initial value, iterates one byte at a time using the table and an eight-bit shift, then complements again before returning.

## Dependencies
Depends on `check.h` for types and threading helpers.

## Integration Points
Acts as the CRC64 provider when the faster CLMUL/generic multi-table configuration is not used.

## Risks
Single-table byte processing is significantly slower on large buffers. Table initialization timing remains correctness-critical in non-constructor builds.

## Test/Build Signals
`HAVE_FUNC_ATTRIBUTE_CONSTRUCTOR` determines whether initialization is eager or guarded with `mythread_once`. The writable internal table is a strong build signal that this is the minimal-footprint path.
