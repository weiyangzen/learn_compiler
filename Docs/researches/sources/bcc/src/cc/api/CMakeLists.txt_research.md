# Research: sources/bcc/src/cc/api/CMakeLists.txt

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/api/CMakeLists.txt`
Minimal build file for the C++ API layer. It compiles `BPF.cc` and `BPFTable.cc` into both `api-static` and `api-objects`, and installs `BPF.h`/`BPFTable.h` as the libbcc public headers. Integration role is to make the API optionally embeddable into the larger static/shared lib composition defined one directory up.
