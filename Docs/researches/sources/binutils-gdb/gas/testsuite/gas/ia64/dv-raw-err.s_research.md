# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-raw-err.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-raw-err.s`
Large negative IA-64 RAW hazard suite covering a wide swath of architectural resources: ARs, CRs, BRs, predicates, PSR bits, region registers, DBR/IBR/PMD/PMC/PKR, and more. Label `L` is mostly just a branch sink; the core integration role is validating GAS’s resource-dependency analyzer and its auto-inserted serialization expectations across privileged/stateful instructions. Risk is enormous complexity: it is broad coverage, but failures can be hard to localize because many resources are modeled implicitly.
