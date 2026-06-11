# Research: sources/binutils-gdb/gas/testsuite/gas/mep/dj2.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mep/dj2.s`
Tiny MeP smoke test with just two `sb` instructions, one using `$fp` and one using `$9`. It likely isolates a very small parser/encoder path without the noise of larger corpora. Study note: use it when you need the smallest valid reproducer for store-byte assembly.
