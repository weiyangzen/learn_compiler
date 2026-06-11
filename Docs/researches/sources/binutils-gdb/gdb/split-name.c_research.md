# Research: sources/binutils-gdb/gdb/split-name.c

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/split-name.c`
- Purpose: utility to split qualified symbol names into module/class components using language-aware rules.
- Important symbols: `split_name(const char *, split_style)` returns `std::vector<std::string_view>` and supports `CXX` (`::` with `cp_find_first_component`) and `DOT_STYLE` (`.` for Ada/Go/D).
- Dependencies: `cp-support.h` for template-aware C++ component parsing, plus C string scanning.
- Integration role: reusable helper for symbol/name handling code that needs structural components without copying strings.
- Risks: returned `string_view`s alias the caller-owned input string, so lifetime must outlive the result. The C++ path assumes `cp_find_first_component` stops on a `:` pair and asserts that structure.
- Study notes: the function is intentionally non-owning and minimal; the C++ branch is smarter than a raw `strstr("::")` split because it delegates template-aware scanning.
