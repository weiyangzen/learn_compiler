# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bundle-bad.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bundle-bad.s`
Purpose: negative tests for instruction bundling directives. It intentionally uses `.bundle_lock` without mode, oversized instructions relative to bundle size, oversized locked sequences, subsection changes inside a lock, setting changes inside a lock, spurious `.bundle_unlock`, and EOF with dangling lock. Integration role is directive-state validation; risk is silent acceptance of malformed bundle regions.
