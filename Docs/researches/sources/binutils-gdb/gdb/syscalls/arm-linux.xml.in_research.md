# Research: sources/binutils-gdb/gdb/syscalls/arm-linux.xml.in

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/arm-linux.xml.in`
- Purpose: ARM syscall template/source before GDB’s grouping/default pass.
- Important data: preserves the same breadth as the final ARM XML, including commented “removed” historical syscalls, time64 entries, and ARM-private syscall numbers above the standard range.
- Dependencies/integration: uses the same two Linux source files as provenance. As with other `.in` files, it omits `groups`, so semantic classification is external to this file.
- Risks/study notes: this file is the best view of raw numbering/history for ARM, while the generated XML is the best view of GDB consumption semantics. When studying ARM support, track where removed entries are intentionally preserved so code does not accidentally treat them as generation mistakes.
