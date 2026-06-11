# Research: sources/binutils-gdb/gdb/features/s390x-core64.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-core64.xml`
Core fragment for true 64-bit S/390x user-space. It defines 64-bit PSW parts and 64-bit `r0`-`r15`, grouped as `psw` and `general`. This is the base shared by all `s390x-*` target manifests in the subset. Risk is low, but confusing it with `s390-core64.xml` would lead to incorrect mental models about split versus unified GPRs.
