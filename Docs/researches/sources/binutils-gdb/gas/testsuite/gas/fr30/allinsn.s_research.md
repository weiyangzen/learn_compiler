# Research: sources/binutils-gdb/gas/testsuite/gas/fr30/allinsn.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/fr30/allinsn.s`
Purpose: broad FR30 acceptance corpus spanning ALU, bit ops, shifts, load/store variants, branches with and without delay slots, coprocessor ops, block move, and interrupt/control instructions. Symbols/config: `foodata`, `footext`, and a `.global` label per mnemonic; delay-slot variants use `:d`/`:D`; immediate-width syntax includes `ldi:8`, `ldi:20`, `ldi:32`. Dependencies/integration: stresses parser, register classes, addressing modes, special registers, and delay-slot encoding. Risks/study: `.global bandh` is followed by label `nadh:`, so symbol/label mismatch is visible and may be intentional to test assembly robustness rather than linkage cleanliness.
