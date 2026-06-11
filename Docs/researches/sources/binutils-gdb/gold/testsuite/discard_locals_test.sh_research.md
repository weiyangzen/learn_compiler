# Research: sources/binutils-gdb/gold/testsuite/discard_locals_test.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/discard_locals_test.sh`
Checks that discardable locals disappear from normal output while `.LC0` survives in relocatable outputs. It integrates both previous C sources and output symbol tables; study it as a precise distinction between “discard all locals” and “keep locals still referenced by relocations.”
