## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PerfectShuffle.h`

This chunk is the tail of AArch64’s perfect-shuffle support header. It contains the end of a large precomputed `PerfectShuffleTable` and several inline mask recognizers used to classify vector shuffle masks as cheap AArch64 shuffle instructions.

Important visible symbols:

- `PerfectShuffleTable`: dense `unsigned` lookup table indexed by 4-lane shuffle masks over values `0..7` plus undef `u` encoded as `8`. Comments document the selected operation and cost, e.g. `vext`, `vzipr`, `vuzpl`, `vtrnr`, `ins`, `vdup`, `copy`.
- `getPerfectShuffleCost(ArrayRef<int> M)`: requires a 4-entry mask, treats negative lanes as undef, handles zero-cost copies from LHS or RHS, then indexes the table as base-9 digits. Cost is stored in the top two bits as `Cost - 1`.
- `isZIPMask(...)`: detects `zip1`/`zip2` style interleaves and reports result half plus operand order.
- `isUZPMask(...)`: detects `uzp1`/`uzp2` even/odd extraction patterns.
- `isTRNMask(...)`: detects `trn1`/`trn2` alternating-lane transpose patterns and operand order.
- `isREVMask(...)`: detects per-block reversal for block sizes 16, 32, 64, or 128 bits.
- `isDUPQMask(...)`: detects splatting an equivalent lane within each segment, returning the lane as `std::optional<unsigned>`.
- `isDUPFirstSegmentMask(...)`: detects repeating lanes from the first segment across all segments.

Dependencies visible in the chunk include LLVM ADT utilities `ArrayRef`, `all_of`, and `enumerate`, standard `std::optional`, and `assert`. The code is inline in `namespace llvm`, so consumers can cheaply query shuffle legality/cost during target lowering or combine logic without a separate runtime table API.

Integration role: this header provides fast pattern classification for AArch64 SIMD shuffle lowering. The table handles 4-lane “perfect shuffle” costs, while the predicate helpers recognize scalable/general mask forms for AArch64 instructions like ZIP, UZP, TRN, REV, and DUP-like operations.

Risks and study notes:

- `getPerfectShuffleCost` asserts `M.size() == 4` and each defined lane `< 8`; callers must normalize larger vector masks before using it.
- Negative mask entries are consistently treated as undef/poison in most helpers.
- All-undef masks generally do not match ZIP/TRN/UZP because those helpers require a unique result pattern.
- `isDUPQMask` reads `Mask[0]` as unsigned before checking undef; a negative first lane becomes a large value and returns `nullopt`, so this helper does not accept an undef first lane as the splat source.
- The table is generated-looking and ABI/tooling relevant: changing encodings, cost extraction, or mask indexing would silently affect codegen cost decisions.
