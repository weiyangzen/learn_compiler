# Research: sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_xml.hpp

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/catch2/catch2/reporters/catch_reporter_xml.hpp`
Declares `XmlReporter`, its timer, `XmlWriter`, section-depth state, and all major streaming/listing hooks. This is the interface for the native XML export path and optional stylesheet hook via `getStylesheetRef()`. Study note: it is non-final, unlike several other reporters, likely to allow stylesheet-specialized subclasses.
