# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-ptwrite.S

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-ptwrite.S`
64-bit generated PTWRITE assembly equivalent of the i386 version, with `%edi` parameter passing and 8-byte DWARF addresses. It again embeds inline-origin info for `_ptwrite32`, making it valuable for debugger tests around instruction tracing plus debug-info attribution. Risk is tight coupling to x86_64 SysV ABI and GCC-generated DWARF.
