# Research: sources/binutils-gdb/gdb/pager.h

Source group: `group-000336-7c812df3252a`
Grouped report: `Docs/researches/groups/group-000336-7c812df3252a_research.md`

## `sources/binutils-gdb/gdb/pager.h`
Purpose: Declares `pager_file`, a `ui_file` wrapper that adds output paging, wrapping, indentation-aware line buffering, and style propagation.

Important symbols/configuration:
- `pager_file : public wrapped_file<ui_file_up>`.
- Overrides `write`, `puts`, `emit_style_escape`, `flush`, `wrap_here`, `puts_unfiltered`, `vprintf`.
- Private helpers: `prompt_for_continue`, `check_for_overfull_line`, `flush_wrap_buffer`, `set_stream_style`.
- State:
  - `m_wrap_buffer`, `m_wrap_indent`, `m_wrap_column` for deferred wrapping.
  - `m_applied_style`, `m_wrap_style`, `m_stream_style` for ANSI/style synchronization.
  - `m_paging` to temporarily bypass normal wrap-buffer behavior during pager prompts.

Dependencies:
- Built on `ui-file.h` abstractions and style objects (`ui_file_style`).
- Assumes underlying `m_stream` may or may not support style escapes.

Integration role:
- Central output adapter for paginated CLI/UI rendering.
- Preserves styling while delaying wraps and prompting when screen space is exhausted.

Risks:
- Style state is split across buffered vs flushed content; bugs here would show as ANSI/style leakage around wraps/prompts.
- `m_paging` changes method behavior implicitly, so reentrancy or nested paging paths are sensitive.
- Header exposes behavior but not policy constants, so line-counting rules live elsewhere.

Study notes:
- The important design choice is deferred output: characters can be counted before they are flushed.
- `puts_unfiltered` explicitly flushes the wrap buffer first, which is a useful clue for callers needing raw output.
