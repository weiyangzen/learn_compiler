# Research: sources/babeltrace/src/plugins/ctf/common/src/null-cp-finder.hpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/null-cp-finder.hpp`

Purpose: provides a small stateful utility to find the first encoded U+0000 codepoint across buffer boundaries when decoding UTF-8/16/32 string data incrementally.

Important symbols/configuration:
- Templated class `NullCpFinder<CodeUnitLenV>`.
- `findNullCp(const bt2c::ConstBytes buffer)` returns an iterator just past the encoded null codepoint, or `std::nullopt`.
- Internal carry state: `_mCodeUnitBuf` and `_mCodeUnitBufLen`.

Dependencies:
- `bt2c::ConstBytes` alias type.
- Standard library `std::array` and `std::optional`.

Integration role:
- Used by `MsgIter` when handling raw string data for UTF-16 and UTF-32 encodings where a null codepoint may straddle medium buffers.
- Avoids forcing the medium/item layer to align buffers on code-unit boundaries.

Risks:
- The implementation only detects all-zero code units; correctness depends on upstream already knowing endianness and code-unit width.
- State persists across calls, so callers must reinitialize or replace the finder when starting a new string; `MsgIter` does this explicitly.
- `_mCodeUnitBuf` is not zero-initialized in the class definition, but correctness depends only on bytes up to `_mCodeUnitBufLen`.

Study notes:
- The large comment is effectively the design spec; it explains why this helper exists better than the code alone.
- This class is intentionally minimal and reusable for any incremental fixed-width Unicode decoding path.
