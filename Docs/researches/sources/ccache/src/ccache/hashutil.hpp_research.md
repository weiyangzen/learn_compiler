# Research: sources/ccache/src/ccache/hashutil.hpp
## Purpose
Declares the higher-level hashing helpers and source-code result flags used by direct mode and compiler-check logic.

## Important APIs/Data Structures
- `enum class HashSourceCode` with `ok`, `error`, `found_date`, `found_time`, and `found_timestamp`.
- `using HashSourceCodeResult = util::BitSet<HashSourceCode>;`
- Function declarations for temporal-macro scanning, source/binary hashing, and command-output hashing.

## Control Flow
- No implementation here; the API distinguishes source hashing from binary hashing because source hashing may report extra semantic flags.

## Dependencies
- Depends on `Hash`, `util::BitSet`, filesystem paths, and forward-declared `Config`/`Context`.

## Integration Points
- Included by manifest logic, inode cache interfaces, and code that hashes compiler checks or extra files.

## Risks
- The result-bitset contract is subtle: callers must inspect flags like `found_time` rather than assuming a successful hash implies direct-mode safety.

## Test/Build Signals
- Clear separation between digest-only and digest-plus-flags APIs makes targeted tests easier.
