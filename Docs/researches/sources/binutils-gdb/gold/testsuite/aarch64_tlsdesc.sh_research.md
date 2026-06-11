# Research: sources/binutils-gdb/gold/testsuite/aarch64_tlsdesc.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_tlsdesc.sh`
Parses `aarch64_tlsdesc.stdout` to verify that the GOT/TLSDESC address implied by relocation records matches the immediates seen in `ldr` and `add`, and that `adrp` resolves to page `0`. Dependencies are standard text tools plus a stable dump format; the risk is formatting sensitivity rather than semantic ambiguity.
