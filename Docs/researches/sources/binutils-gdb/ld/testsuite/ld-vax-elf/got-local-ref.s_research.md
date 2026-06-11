# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-ref.s`
Baseline VAX GOT/local reference test without addends. `foo` materializes addresses of `bar_hidden`, `bar_visible`, and `baz`. Purpose is simple visibility/locality relocation coverage. Study note: compare with the `-off-*` files for addend behavior.
