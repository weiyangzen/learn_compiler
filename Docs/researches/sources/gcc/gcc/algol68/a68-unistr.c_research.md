# Research: sources/gcc/gcc/algol68/a68-unistr.c

## Purpose
This file provides UTF-8/Unicode conversion helpers for the Algol 68 front end. It decodes UTF-8 into Unicode scalar values or UTF-32 buffers and encodes scalar values back into UTF-8, with behavior tailored for scanner/front-end use.

## Important APIs/data structures
- `a68_u8_mbtouc(uint32_t *puc, const uint8_t *s, size_t n)`: front-end facing UTF-8 decoder for one character, consuming some bytes even on malformed input and returning replacement character `0xfffd`.
- `a68_u8_uctomb(uint8_t *s, uint32_t uc, ptrdiff_t n)`: encodes one Unicode scalar into UTF-8.
- `a68_u8_to_u32(const uint8_t *s, size_t n, uint32_t *resultbuf, size_t *lengthp)`: converts an entire UTF-8 buffer to UTF-32/UCS-4.
- Internal helper `u8_mbtoucr` is a stricter decoder used by the bulk conversion routine.
- Main data types are `uint8_t`, `uint32_t`, and dynamically allocated UTF-32 buffers.

## Control flow
- Both decoders classify by leading byte length and then validate continuation bytes and Unicode range constraints.
- `a68_u8_mbtouc` is lenient for scanner use: on malformed or incomplete input it returns a replacement code point and a positive byte-consumption count so callers can keep advancing.
- `u8_mbtoucr` is stricter: it returns `-1` for invalid sequences and `-2` for incomplete ones, allowing `a68_u8_to_u32` to fail the whole conversion with `errno = EILSEQ`.
- `a68_u8_to_u32` iterates through the input, decodes one code point at a time, grows the destination buffer geometrically with `xmalloc`/`xrealloc`, optionally copies out of a caller-supplied buffer, and shrinks the final allocation when possible.
- `a68_u8_uctomb` determines the UTF-8 length class, rejects surrogate halves and out-of-range code points, and emits bytes with a fallthrough switch.

## Dependencies
- Includes `a68.h` for declarations and allocation helpers, plus GCC/system headers for memory and errno facilities.
- Uses `xmalloc`, `xrealloc`, `memcpy`, and `errno`.
- The file notes it is adapted from gnulib `unistr`, so its logic follows gnulib-style UTF-8 validation rules.

## Integration points
- Declared in `a68.h`, so scanner or string-processing code elsewhere in the front end can use it for source decoding and character-literal handling.
- The split between tolerant single-character decoding and strict bulk conversion gives the front end two different integration modes: resilient scanning vs fail-fast full-string conversion.

## Risks
- The difference between `a68_u8_mbtouc` and `u8_mbtoucr` is subtle; callers must choose the right error model.
- Memory ownership in `a68_u8_to_u32` depends on whether `resultbuf` is supplied; misuse could leak or double-free in callers.
- Returning replacement characters on malformed single-character input may hide encoding issues if callers do not separately track diagnostics.

## Test/build signals
- The exported declarations in `a68.h` make this a public utility for the front end.
- Useful behavioral signals are correct handling of ASCII, valid 2/3/4-byte UTF-8, invalid continuation bytes, incomplete sequences, surrogate ranges, and empty input buffers.
- Because the file is adapted from gnulib-style code and has explicit error-path returns, edge-case encoding tests would be especially valuable even though none are embedded here.
