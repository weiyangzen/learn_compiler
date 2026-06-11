# Research: sources/babeltrace/tests/utils/common.hpp

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/common.hpp`
Small C++ test helper exposing `forEachMipVersion(FuncT&&)` over `0..bt2::getMaximalMipVersion()`. Dependency is `cpp-common/bt2/mip.hpp`; integration role is parameterizing tests across all supported MIP versions. Risk is minimal and bounded to the external maximum version API.
