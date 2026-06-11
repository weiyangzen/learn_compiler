# Research: sources/bcc/examples/usdt_sample/usdt_sample_lib1/CMakeLists.txt

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/CMakeLists.txt`
Purpose: builds the shared library that exposes the operation API and embeds both FOLLY USDT probes and SystemTap SDT probes. It also generates the SDT header and object with `dtrace`.

Important symbols/configuration: exports cache vars for include/src/link directories and generated artifact paths; `add_library(usdt_sample_lib1 SHARED lib1.cpp)` plus `target_include_directories` pulling in a FOLLY tracing header path. Custom targets `_HDR` and `_OBJ` run `dtrace -h` and `dtrace -G`, and the library target depends on both.

Dependencies/integration/risk/study notes: this file encodes the sample’s binary-tooling story: one library with two probe mechanisms. It assumes `dtrace` is present and uses shell commands like `rm -f`/`rm -rf` directly, which are portable enough for the intended Linux sample but not especially CMake-native.
