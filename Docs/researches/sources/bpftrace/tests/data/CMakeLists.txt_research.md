# Research: sources/bpftrace/tests/data/CMakeLists.txt

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/data/CMakeLists.txt`
- Purpose: builds and embeds test fixture binaries/data for BTF and DWARF-driven tests.
- Key symbols: custom `bpf()` macro produces `data_source.btf`, function metadata, and `data_source_exe`; `embed()` converts BTF and executable bytes into headers; separate `data_source_cxx` executable is built with debug info for C++ field-analysis tests.
- Integration/risk/study notes: this is build-system glue for binary/tooling-relevant fixtures. The comment notes BTF lacks C++ support, which explains why C++ coverage uses executable debug info rather than embedded BTF.
