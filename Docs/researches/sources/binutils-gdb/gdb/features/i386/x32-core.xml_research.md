# Research: sources/binutils-gdb/gdb/features/i386/x32-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/i386/x32-core.xml`
Defines the `org.gnu.gdb.i386.core` feature for x32 targets: 64-bit x86 GPRs plus 32-bit `eflags`, segment registers, x87 stack registers, and x87 control/status words. Key schema items are the `i386_eflags` flag layout and use of named external types like `i387_ext`; this plugs into GDB’s XML target-description parser via `gdb-target.dtd`. Main risk/study point is ABI subtlety: x32 uses 64-bit registers but ILP32 user-space conventions, which this file does not encode directly, and the sparse/blank flag bits must stay aligned with consumer expectations.
