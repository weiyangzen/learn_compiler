# Research: sources/cmake/Utilities/cmzlib/inflate.h

## Purpose
`inflate.h` defines the private state machine and internal data structures for the DEFLATE decoder. It is the internal counterpart to `inflate.c`, describing wrapper/header parsing states, decode-table storage, window state, and dictionary/check metadata.

## Important APIs/data structures
- Wrapper support macro: optional `GUNZIP`.
- Enum `inflate_mode`, covering:
  - wrapper parsing (`HEAD` through `DICT`),
  - block-type and table parsing (`TYPE` through `CODELENS`),
  - content decoding (`LEN_` through `LIT`),
  - trailer and terminal states (`CHECK`, `LENGTH`, `DONE`, `BAD`, `MEM`, `SYNC`).
- `struct inflate_state`, containing:
  - stream linkage and current mode,
  - wrapper/check configuration (`wrap`, `flags`, `check`, `head`, `dmax`),
  - sliding window metadata (`wbits`, `wsize`, `whave`, `wnext`, `window`),
  - bit accumulator (`hold`, `bits`),
  - in-progress copy/decode fields (`length`, `offset`, `extra`),
  - decode-table pointers and root-bit widths (`lencode`, `distcode`, `lenbits`, `distbits`),
  - temporary code-length storage (`lens`, `work`, `codes`),
  - permissiveness and debug/progress fields (`sane`, `back`, `was`).

## Control flow
- The enum and the embedded comments document the intended transition graph for `inflate.c`:
  - wrapper parsing,
  - block decoding,
  - trailer validation,
  - terminal/error recovery.
- The struct layout mirrors that flow: header fields first, then window state, then bit-buffer state, then decode-table-building storage.

## Dependencies
- Depends on zlib public types and on `code`/`ENOUGH` from `inftrees.h`, which must be visible before defining the trailing decode-table fields.
- Used primarily by `inflate.c` and `inffast.c`.

## Integration points
- `inflate.c` owns this state object end-to-end.
- `inffast.c` relies on the exact meaning of the decode-table pointers, bit accumulator, and window fields.
- `gzread.c` interacts with gzip-related behavior indirectly through `inflate.c`, which uses `gz_headerp head` stored here.

## Risks
- This header is highly coupled to the decoder implementation; changing enum order or struct fields without updating state checks and restore logic will break runtime behavior.
- `codes[ENOUGH]` depends on table-size assumptions documented in `inftrees.h`; if root-table sizes change, this storage can become insufficient.
- The struct is used for state copying in `inflateCopy()`, so pointer-vs-inline field decisions matter for deep-copy correctness.

## Test/build signals
- Decoder tests that exercise each major mode transition are the best validation of this header’s invariants.
- `inflateStateCheck()` in `inflate.c` directly validates that `mode` stays between `HEAD` and `SYNC`, so enum changes must keep that contract in mind.
- Builds with and without gzip support validate whether `GUNZIP`-guarded fields and state usage remain coherent.
