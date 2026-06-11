# Research: sources/babeltrace/tests/lib/utils/run-in.hpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/utils/run-in.hpp`
- Purpose/key symbols: Declares the `RunIn` hook interface (`onQuery`, `onCompInit`, `onMsgIterInit`, `onMsgIterNext`) and the `runIn()` entry point.
- Dependencies/integration: Pulls in self-component/self-port/self-message-iterator wrapper types so test code can override lifecycle callbacks with type-safe C++ APIs.
- Risks/study notes: The header is intentionally small; its main role is to standardize graph-context test scaffolding. Study this before reading tests that subclass `RunIn`.
