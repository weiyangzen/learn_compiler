# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/lsr_u64.c

## Purpose
This file checks same-width logical right shifts for `svuint64_t`. Its 33 wrappers, from `lsr_u64_m_tied1` through `lsr_64_u64_x_untied`, verify that typed and overloaded `svlsr` spellings lower correctly across merge, zeroing, and x-form predicates.

## Important APIs/Data Structures
The key APIs are `svlsr_u64_m`, `svlsr_m`, `svlsr_n_u64_m`, `svlsr_u64_z`, `svlsr_z`, `svlsr_n_u64_z`, `svlsr_u64_x`, `svlsr_x`, `svlsr_n_u64_x` and the shared wrapper macros in `test_sve_acle.h`. The operative data structures are unsigned data vectors of type `svuint64_t`, same-width shift-count vectors, predicate `p0`, and scalar counts delivered in `x0` for the `_n_` entry points.

## Control Flow
The file first exercises `_m` wrappers, then `_z`, then `_x`. Inside each group it varies operand tying, explicit reverse ordering that can become `lsrr`, untied cases that may require `movprfx`, scalar-count splats, and immediate counts `1`, `63`, and `64`.

## Dependencies
Dependencies include `test_sve_acle.h`, the SVE ACLE overload family, and GCC's regex-based `check-function-bodies` flow declared by `check-function-bodies "**" "" "-DCHECK_ASM"`. The backend must support both `lsr` and reverse-form `lsrr` selection.

## Integration Points
Integration is mostly about operand aliasing: the front end resolves the overloads, and the backend then decides whether the shift can stay in-place, needs `movprfx`, or can be emitted as a reverse-form instruction while still matching the expected regex.

## Risks
The coverage is broad for assembly shape but still brittle. Small allocator or combiner changes can reorder aliases, suppress `movprfx`, or prefer another equivalent form around the `64` boundary without changing semantic behavior.

## Test/Build Signals
This is a compile-only signal. Passing `check-function-bodies "**" "" "-DCHECK_ASM"` means every wrapper body matched its adjacent regex, and the representative mnemonics are `lsr`, `mov`, `movprfx`, `lsrr`; no runtime checking of right-shifted values is performed.
