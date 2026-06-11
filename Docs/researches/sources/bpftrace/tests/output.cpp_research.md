# Research: sources/bpftrace/tests/output.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/output.cpp`
- Purpose: tests text formatting of linear histogram maps.
- Important symbols: `output::TextOutput`, `format(*bpftrace, no_c_defs, *mock_map)`, `MapInfo` configured with `Type::lhist_t` and `LinearHistogramArgs`, and mocked `collect_histogram_data()`.
- Dependencies: `bpfmap.h`, `output/text.h`, `types_format.h`, `mocks.h`, `gtest`.
- Integration role: validates one concrete rendering path from collected map data to user-visible textual output.
- Risks/study notes: formatting is asserted byte-for-byte, including spacing and ASCII bars; suffix handling is explicitly “all buckets use suffix or none do,” which is a display policy encoded by these tests.
