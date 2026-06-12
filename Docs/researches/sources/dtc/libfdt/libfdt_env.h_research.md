# Research: sources/dtc/libfdt/libfdt_env.h

## Purpose
`libfdt_env.h` defines the portable type and endianness environment expected by `libfdt`.

## Important APIs/Data Structures
- Typedefs `fdt16_t`, `fdt32_t`, and `fdt64_t` wrap fixed-width integers with optional sparse/checker attributes.
- `cpu_to_fdt*()` and `fdt*_to_cpu()` inline conversions perform byte-swapping through explicit byte extraction instead of platform byteorder headers.
- `FDT_FORCE` and `FDT_BITWISE` are static-analysis aids when `__CHECKER__` is enabled.

## Control Flow
This header has no runtime control flow beyond tiny inline conversion helpers. Its role is to normalize integer handling across compilers and platforms.

## Dependencies
It depends only on standard headers like `<stdint.h>`, `<stddef.h>`, `<stdbool.h>`, and `<string.h>`.

## Integration Points
Both the public and private `libfdt` headers include this file. Any consumer compiling against `libfdt.h` inherits these type and conversion definitions.

## Risks
The conversion logic assumes standard byte-addressable integer layout and fixed-width integer availability. While that is reasonable for supported targets, this file is foundational enough that portability mistakes would affect the entire library.

## Test/Build Signals
The header is installed by Meson and compiled everywhere `libfdt` is used. Cross-platform build success is the primary validation signal.
