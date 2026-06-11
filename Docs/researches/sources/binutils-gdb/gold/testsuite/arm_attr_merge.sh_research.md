# Research: sources/binutils-gdb/gold/testsuite/arm_attr_merge.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_attr_merge.sh`
Simple checker for ARM EABI attribute merging, looking specifically for `Tag_MPextension_use: Allowed` in multiple outputs. It pairs with the `arm_attr_merge_*` assembly files; risk is that the test is intentionally crude and only covers one merged attribute result.
