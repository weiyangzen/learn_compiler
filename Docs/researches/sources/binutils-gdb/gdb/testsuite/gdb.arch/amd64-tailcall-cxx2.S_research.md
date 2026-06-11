# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx2.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx2.S`
Other half of the split C++ tailcall test. `_Z1fi` increments `%edi` and jumps directly to `_Z1gi`; DWARF encodes this as `DW_TAG_GNU_call_site` with `DW_AT_GNU_tail_call` and a parameter value expressed as `DW_OP_GNU_entry_value(reg5) + 1`. Integration role is validating tailcall reconstruction and argument value recovery across a sibling call. Study note: the location list for parameter `x` transitions from live register to derived entry-value, which is central.
