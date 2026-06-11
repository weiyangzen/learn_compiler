# Research: sources/bcc/examples/cpp/pyperf/CMakeLists.txt

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/pyperf/CMakeLists.txt`
- Purpose: build recipe for the `PyPerf` C++ example tool.
- Important symbols/deps: includes BCC and vendored libbpf UAPI headers; builds `PyPerf` from multiple translation units including `Py36Offsets.cc`; links `bcc-static` by default and `bcc-shared` when using packaged libbpf.
- Integration/risk/study: links `bcc-static` unconditionally and then conditionally links again, which is harmless but redundant and worth noticing.
