# Research: sources/gcc/gcc/d/dmd/common/outbuffer.h

## Purpose
This header declares the DMD-side output buffer abstraction used for string/data accumulation, formatting, and buffer extraction. It is a shared utility for diagnostics, documentation generation, identifier formatting, and code/text emission.

## Important APIs/data structures
- `struct OutBuffer`
  - storage: `DArray<unsigned char> data`, `offset`, `notlinehead`, `fileMapping`
  - formatting state: `doindent`, `spaces`, `level`
- Core methods: `reserve`, `setsize`, `reset`, `write`, `writestring`, `printf`, `vprintf`, `writeUTF8`, `writeUTF16`, `fill0`, `insert`, `remove`, `peekChars`, `extractChars`, `extractData`, `destroy`.
- Constructor/destructor manage heap ownership through `mem.xfree`.

## Control flow
`OutBuffer` is stateful and append-oriented. Writers reserve/grow storage, emit bytes or formatted text, optionally manage indentation/newline state, and finally either peek at null-terminated contents or transfer ownership with extraction helpers. Mutation helpers also support in-place insertion, deletion, and bracket-style wrapping.

## Dependencies
- `../root/dsystem.h`, `dcompat.h`, `rmem.h`
- `RootObject` for object-based write overloads.

## Integration points
- Widely used by DMD subsystems; in this subset it is referenced by documentation generation interfaces and appears in many surrounding DMD sources.
- Suitable for any path that needs C++-side text assembly without relying on C++ streams.

## Risks
- Manual memory ownership and extract/peek semantics require discipline; double-free or stale-pointer bugs are possible if callers misuse extracted buffers.
- The comment notes that state and destructor must stay synchronized with the D implementation, so cross-language drift is a real maintenance hazard.

## Test/build signals
- Signals come from documentation, diagnostics, identifier formatting, and any text-producing subsystem that relies on buffer growth and extraction.
- Regressions usually show as malformed output, missing null terminators, or memory-management failures.
