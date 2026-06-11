# Research: sources/bcc/examples/usdt_sample/usdt_sample_app1/CMakeLists.txt

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/usdt_sample_app1/CMakeLists.txt`
Purpose: builds the sample executable that generates traceable operations. It is a thin app target wrapper around `main.cpp`.

Important symbols/configuration: `add_executable(usdt_sample_app1 main.cpp)` and `target_link_libraries(... usdt_sample_lib1 pthread)`. There are no app-specific compile options here.

Dependencies/integration/risk/study notes: the link dependency on `usdt_sample_lib1` is the key integration point, since all USDT probe emission lives there. `pthread` is required because the app and library use futures/async work.
