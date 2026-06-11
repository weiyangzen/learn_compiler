# Research: sources/babeltrace/src/cli/babeltrace2-plugins.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-plugins.h`
Purpose: declaration surface for global plugin-registry operations.

Important symbols/configuration: exposes lifecycle, lazy loading, and borrowing functions for plugins and plugin arrays.

Dependencies/integration/risk/study notes: defines the boundary between parser/executor code and plugin-loader internals; callers must respect borrowed-pointer lifetime relative to global registry lifetime.
