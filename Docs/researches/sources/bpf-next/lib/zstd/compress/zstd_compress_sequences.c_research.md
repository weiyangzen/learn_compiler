# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_sequences.c

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_sequences.c`
- Purpose: implements sequence entropy decisions and sequence bitstream encoding using FSE.
- Important symbols/configuration: `kInverseProbabilityLog256`, `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, `ZSTD_crossEntropyCost()`. `ZSTD_useLowProbCount()` and `ZSTD_NCountCost()` encode important heuristics for normalized-count generation.
- Dependencies: depends on `zstd_compress_sequences.h`, FSE state/table APIs, and sequence definitions from compressor internals. Uses default norms/bit tables (`LL_bits`, `ML_bits`, default norms) defined in shared zstd internals.
- Integration role: this is the bridge from collected `SeqDef` arrays and code tables to the on-wire sequences section. It is also used by entropy-stat building to choose among `set_basic`, `set_rle`, `set_repeat`, and `set_compressed`.
- Risks: correctness depends on ctable symbol coverage and valid counts; repeat-table reuse can error if previous tables cannot represent current symbols. The compressed-table path mutates `count[codeTable[nbSeq-1]]` temporarily, so callers must treat counts as scratch data.
- Study notes: read in two passes: first the cost model (`ZSTD_selectEncodingType()`), then the serializer (`ZSTD_encodeSequences_body()`). The long-offset path is worth special attention because it splits offset bits to stay within stream accumulator limits.
