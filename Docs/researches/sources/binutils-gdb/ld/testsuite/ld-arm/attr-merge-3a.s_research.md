# Research: sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-3a.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-3a.s`
Purpose: ARM EABI attribute fixture with mostly low/legacy values (`arm7tdmi`, `softvfp`, Thumb-1 only, many ABI tags explicitly set). Role/deps: pairs with `attr-merge-3b.s` so `ld` can merge a dense `.ARM.attributes` set; study the exact tag numbers/strings because merge policy is tag-specific and easy to regress.
