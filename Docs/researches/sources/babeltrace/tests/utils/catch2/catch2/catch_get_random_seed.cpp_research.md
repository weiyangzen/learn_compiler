# Research: sources/babeltrace/tests/utils/catch2/catch2/catch_get_random_seed.cpp

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/catch_get_random_seed.cpp`
Purpose: exposes the active Catch2 RNG seed from current context. Important symbol: `getSeed()`. Dependencies/integration: reaches through `getCurrentContext().getConfig()->rngSeed()`. Study note: tiny adapter, but useful for deterministic repro reporting.
