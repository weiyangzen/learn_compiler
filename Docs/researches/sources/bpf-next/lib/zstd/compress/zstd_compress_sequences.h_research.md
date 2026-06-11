# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_sequences.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_sequences.h`
- Purpose: declares internal APIs for choosing FSE encoding types, building sequence tables, and writing the sequences section.
- Important symbols/configuration: `ZSTD_DefaultPolicy_e`, `ZSTD_selectEncodingType()`, `ZSTD_buildCTable()`, `ZSTD_encodeSequences()`, `ZSTD_fseBitCost()`, `ZSTD_crossEntropyCost()`.
- Dependencies: includes `zstd_compress_internal.h` for `SeqDef`, `../common/fse.h` for FSE types, and `../common/zstd_internal.h` for strategy/encoding enums.
- Integration role: shared by entropy-stat builders and superblock code that need both cost estimation and actual sequence serialization.
- Risks: interface assumes callers provide valid code tables, counts, workspace, and prior/default tables; there is little defensive structure at the declaration layer.
- Study notes: this header exposes the sequence-encoding decision surface; pair it with the `.c` file and with superblock estimation logic, which reuses the same cost primitives.
