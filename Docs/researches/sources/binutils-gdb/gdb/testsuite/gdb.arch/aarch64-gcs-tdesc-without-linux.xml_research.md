# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-tdesc-without-linux.xml

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-gcs-tdesc-without-linux.xml`
Purpose: target-description XML defining AArch64 core registers plus a GCS register without a Linux feature block. Important symbols/configuration: `org.gnu.gdb.aarch64.core` CPSR flags and regs `x0`-`pc`, plus `org.gnu.gdb.aarch64.gcs` reg `gcspr` at regnum `90`; dependency is GDB target-description XML parsing and `gdb-target.dtd`. Integration/risk/study: this isolates register-description logic from OS feature descriptions; risk is regnum/schema mismatch if the consumer expects a different numbering or feature composition.
