# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-2-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-2-invalid.s`
Negative tests for SME2 predicate-pair `whilege`, checking required consecutive predicate ranges, forbidding `pn`, rejecting missing type suffixes, disallowing `w` registers and `sp`, and catching malformed tuple syntax. The risk area is tuple parsing plus feature-specific register-class restrictions.
