# Chunk Research: chunk_8a586e3a60b1_0006

Source path: `sources/gcc/libcpp/uname2c.h`
Line range: 17668-19341

## APIs

This chunk is the final generated-data region of `uname2c.h`; it defines no functions or macros, but it does provide static tables and a constant consumed by `sources/gcc/libcpp/charset.cc`:

- Tail of `static const unsigned char uname2c_tree[...]`: lines 17668-19307 continue and close the serialized radix tree used to map Unicode character names and aliases to code points.
- `static const cppchar_t uname2c_pairs[]`: lines 19309-19329 define low/high inclusive code point ranges for generated Unicode names. Groups are separated by `0` sentinels.
- `static const unsigned char uname2c_generated[]`: lines 19331-19338 map synthetic generated-name markers in the radix tree to offsets into `uname2c_pairs`.
- `static const unsigned int uname2c_max_name_len = 88`: line 19340 gives consumers a compile-time upper bound for Unicode name buffers and strict lookup prechecks.

The visible generated range groups are:

- `HANGUL SYLLABLE `: `0xac00..0xd7a3`, the NR1 generated-name rule.
- `CJK UNIFIED IDEOGRAPH-`: multiple NR2 ranges from `0x3400..0x4dbf`, `0x4e00..0x9fff`, `0x20000..0x2a6df`, `0x2a700..0x2b73f`, `0x2b740..0x2b81d`, `0x2b820..0x2cead`, `0x2ceb0..0x2ebe0`, `0x2ebf0..0x2ee5d`, `0x30000..0x3134a`, `0x31350..0x323af`, and `0x323b0..0x33479`.
- `EGYPTIAN HIEROGLYPH-`: `0x13460..0x143fa`.
- `TANGUT IDEOGRAPH-`: `0x17000..0x187ff` and `0x18d00..0x18d1e`.
- `KHITAN SMALL SCRIPT CHARACTER-`: `0x18b00..0x18cd5`.
- `NUSHU CHARACTER-`: `0x1b170..0x1b2fb`.
- `CJK COMPATIBILITY IDEOGRAPH-`: `0xf900..0xfa6d`, `0xfa70..0xfad9`, and `0x2f800..0x2fa1d`.

## Control Flow

There is no executable control flow in this range. Runtime behavior is driven by `charset.cc` walking the data:

- `_cpp_uname2c` starts at `uname2c_tree` and decodes one serialized radix-tree node at a time. The node format is documented in `makeuname2c.cc`: a first byte encodes either a one-character key or a key length, bit `0x40` indicates a code point, offsets into `uname2c_dict` supply multi-character keys, optional three-byte code point fields encode values and child/sibling flags, and ULEB128 child offsets point to child nodes.
- If the decoded node's code point is in the reserved generated marker range `0xd800 + index`, `_cpp_uname2c` dispatches to generated-name handling instead of returning that marker directly.
- Marker `0xd800` invokes Hangul NR1 parsing using `hangul_syllables` and `hangul_count` in `charset.cc`.
- Other generated markers invoke NR2 parsing: the remaining input must be a 4- or 5-digit hexadecimal suffix, then `uname2c_generated[marker - 0xd800]` selects an offset into `uname2c_pairs`, and the parsed code point must fall within one of the corresponding sentinel-terminated ranges.
- `uname2c_max_name_len` is used before strict named-universal-character lookup and to size temporary buffers for loose UAX44-LM2 matching.

## State

All state in this chunk is immutable static data:

- `uname2c_tree` is serialized lookup state. The chunk starts inside the array, so the root, earlier subtrees, and full declared length are outside this range.
- `uname2c_pairs` is a flattened list of inclusive generated-name ranges. `0` sentinel entries terminate each generated prefix group.
- `uname2c_generated` stores offsets, not code points. The visible values `0`, `3`, `26`, `29`, `34`, `37`, and `40` are indexes into `uname2c_pairs`; they must align with the group layout and sentinels in `uname2c_pairs`.
- `uname2c_max_name_len` is a generated maximum over the input Unicode names and aliases. It controls stack buffer sizing in `charset.cc`, so it is part of the ABI-like contract between the generated header and the lookup implementation.

This chunk mutates no runtime state. The only mutable state involved in lookup is in consumers, such as the `uname2c_data` scratch structure used when `_cpp_uname2c_uax44_lm2` asks `_cpp_uname2c` to construct a canonical spelling suggestion.

## Dependencies

Local type dependencies:

- `cppchar_t` must be defined before including `uname2c.h`; `charset.cc` includes this header after its character type setup.
- The tail of `uname2c_tree` depends on the earlier `uname2c_dict` string table and earlier bytes in the same `uname2c_tree` array.

Generator dependencies:

- `sources/gcc/libcpp/makeuname2c.cc` generates this header from Unicode data files. Its comments define the radix-tree binary format used by the visible bytes.
- `makeuname2c.cc` emits `uname2c_tree`, `uname2c_pairs`, `uname2c_generated`, and `uname2c_max_name_len` together; manual edits to one table without regenerating all related tables are unsafe.
- The generated ranges correspond to Unicode generated-name rules documented in the generator as Unicode 16.0 Table 4-8, while this checked-in generated header carries the file prologue copyright/version context from earlier lines.

Consumer dependencies:

- `_cpp_uname2c` in `charset.cc` decodes `uname2c_tree`, reads `uname2c_dict`, tests generated markers against `ARRAY_SIZE (uname2c_generated)`, and indexes `uname2c_pairs` through `uname2c_generated`.
- `_cpp_uname2c_uax44_lm2` uses `uname2c_max_name_len` for the loose-matching normalized-name buffer and for canonical-name suggestions.
- Named universal character escape parsing uses `_cpp_uname2c` for `\N{...}` validation and for identifier-position handling.

## Risks

- The chunk begins in the middle of `uname2c_tree`. A local visual audit cannot verify root reachability, sibling ordering, child offsets, declared array size, or whether the first visible byte sequence is aligned to a node boundary.
- The serialized tree is compact and offset-based. A single inserted, removed, or changed byte can corrupt many lookups, because child offsets are relative to later byte positions.
- `uname2c_pairs` and `uname2c_generated` must remain synchronized. If a sentinel or range pair is added or removed without updating `uname2c_generated` offsets, generated names can validate against the wrong script range.
- Generated marker code points occupy surrogate-range values beginning at `0xd800`. Consumers rely on these values being internal sentinels, not returned Unicode scalar values.
- NR2 generated names accept only 4- or 5-digit hexadecimal suffixes in `charset.cc`; range updates beyond this shape would require consumer logic changes, not just table regeneration.
- `uname2c_max_name_len` affects stack buffer bounds. If it is too small, valid loose-match inputs can be rejected or canonicalization can truncate by early failure; if too large, stack usage grows in each lookup path using the constant.
- The table is generated from external Unicode inputs. Updates to Unicode data, NameAliases, or generator rules can change this chunk heavily, making hand-maintained patches brittle.

## Unresolved Cross-Chunk References

- The start of `uname2c.h`, the complete `uname2c_dict`, the declaration and beginning of `uname2c_tree`, and most tree bytes are outside this chunk.
- The exact declaration size of `uname2c_tree` and all earlier node offsets must be resolved from earlier chunks.
- The generator's `generated_ranges` table and validation logic are in `makeuname2c.cc`, not in this generated header chunk.
- Consumer lookup logic is in `charset.cc`; this chunk only provides the data it decodes.
- Full Unicode input provenance, including `UnicodeData.txt`, `NameAliases.txt`, and repository regeneration instructions, is outside this line range.
