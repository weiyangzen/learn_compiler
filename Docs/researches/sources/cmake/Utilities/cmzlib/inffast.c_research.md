# Research: sources/cmake/Utilities/cmzlib/inffast.c

## Purpose
`inffast.c` contains `inflate_fast()`, the performance-critical fast path for DEFLATE decoding when the caller provides enough input and output space. It bypasses much of the general `inflate()` state machine overhead for the common literal/length-distance decoding loop.

## Important APIs/data structures
- Single internal API: `inflate_fast(z_streamp strm, unsigned start)`.
- Uses `inflate_state` fields copied into locals:
  - `hold`, `bits`,
  - `lencode`, `distcode`, `lenbits`, `distbits`,
  - `wsize`, `whave`, `wnext`, `window`,
  - `sane`, and under `INFLATE_STRICT`, `dmax`.
- Uses decode-table entries of type `code` from `inftrees.h`.

## Control flow
- Assumes entry from `inflate.c` with `state->mode == LEN`, at least 6 bytes of input, at least 258 bytes of output room, and fewer than 8 bits already buffered.
- Copies stream and state fields into locals to reduce pointer chasing.
- Repeatedly:
  - refills the bit accumulator,
  - decodes a length/literal table entry,
  - either emits a literal, resolves a length and then a distance, or recognizes end-of-block/error,
  - copies match bytes either from the already-produced output or from the circular history window.
- Handles second-level Huffman tables by following the `code.op` table-link encoding.
- On exit, backs up unused whole bytes from the bit accumulator and writes local state back into `strm` and `inflate_state`.

## Dependencies
- Includes `zutil.h`, `inftrees.h`, `inflate.h`, and `inffast.h`.
- Depends on the decode tables produced by `inflate_table()` in `inftrees.c` and selected by `inflate.c`.
- Assumes the broader inflater has already validated enough context to enter this fast path safely.

## Integration points
- Called from the main `inflate()` loop in `inflate.c` when conditions favor the optimized decoder.
- Uses the same `inflate_state` and window contents that the generic match/literal handling path updates.
- Error messages and resulting mode transitions (`TYPE`, `BAD`) feed back into the outer state machine in `inflate.c`.

## Risks
- The function is deliberately aggressive about assumptions on available input/output and current state. If call-site preconditions drift, this code can misbehave quickly.
- It contains specialized window-copy branches, including wraparound handling, and strict/lenient invalid-distance behavior; bugs here tend to be data-dependent and hard to isolate.
- Local copies improve speed but raise maintenance risk because every state field restored on exit must stay in sync with the broader inflater.
- Optional assembly replacement (`ASMINF`) can bypass this C implementation entirely.

## Test/build signals
- Throughput-focused inflate benchmarks primarily exercise this file.
- Regression tests should include long back-references, window wraparound copies, fixed and dynamic blocks, and invalid-distance failures with and without permissive build flags.
- Compile-time flags `INFLATE_STRICT`, `INFLATE_ALLOW_INVALID_DISTANCE_TOOFAR_ARRR`, and `ASMINF` materially change behavior or implementation choice.
