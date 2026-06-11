# Research: sources/babeltrace/src/plugins/common/muxing/muxing.hpp

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/plugins/common/muxing/muxing.hpp`
Declares the `MessageComparator` interface and helper comparison methods, storing only `_mGraphMipVersion` as state. The design keeps most comparison helpers `static`, with MIP-dependent logic isolated in the non-static clock/stream/message comparison methods. Risk/study note: `_compareMessages()` is declared but not defined in the visible implementation and appears unused.
