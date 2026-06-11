# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-tdesc-cpu.xml

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-tdesc-cpu.xml`
Target description XML for ARC HS. It declares architecture `arc:HS` and two features: core registers `r0`..`r25`, `gp`, `fp`, `sp`, `ilink`, `r30`, `blink`, `lp_count`, `pcl`; and aux registers `pc`, `status32`. Integration role is feeding GDB a deterministic register set/order/bitsize definition. Risk is compatibility sensitivity: register naming/order here must match remote protocol expectations.
