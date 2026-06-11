# Research: sources/binutils-gdb/gdb/split-name.h

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/split-name.h`
- Purpose: declaration header for name-splitting support and the `split_style` enum.
- Important symbols: `split_style::{NONE,CXX,DOT_STYLE}` and the `split_name` function prototype.
- Dependencies: explicitly includes `<string_view>` but not `<vector>`, while the API returns `std::vector<std::string_view>`.
- Integration role: small shared interface for language-aware symbol name decomposition.
- Risks: header appears to rely on transitive inclusion of `<vector>`, which is brittle for standalone inclusion.
- Study notes: `DOT_STYLE` is named to avoid a historical Bison/macOS issue; that comment explains the slightly awkward enum name.
