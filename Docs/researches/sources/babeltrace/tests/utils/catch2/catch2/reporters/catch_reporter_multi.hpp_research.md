# Research: sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_multi.hpp

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_multi.hpp`
Declares `MultiReporter` as an `IEventListener` multiplexor holding `m_reporterLikes`, `m_haveNoncapturingReporters`, and `m_insertedListeners`. This is the orchestration interface for combining multiple output consumers under one Catch listener endpoint. Study note: constructor forces `shouldReportAllAssertionStarts = false`, so start events stay opt-in through children.
