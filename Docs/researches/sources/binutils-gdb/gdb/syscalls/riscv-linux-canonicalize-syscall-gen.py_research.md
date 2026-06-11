# Research: sources/binutils-gdb/gdb/syscalls/riscv-linux-canonicalize-syscall-gen.py

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/riscv-linux-canonicalize-syscall-gen.py`
Python generator that emits `gdb/riscv-linux-canonicalize-syscall-gen.c` from `gdb/syscalls/riscv-linux.xml` and `gdb/linux-record.h`. Important symbols are `HEAD`, `TAIL`, `Generator._get_gdb_syscalls`, `Generator._get_arch_syscalls`, `_get_canon_syscalls_lines`, and the hardcoded exception map `{"mmap": "old_mmap"}`; unmatched syscalls become commented-out `case` lines, while unknown runtime values return `gdb_sys_no_syscall`. Dependencies are `argparse`, `re`, `xml.etree.ElementTree`, `pathlib`, the RISC-V XML table, and `linux-record.h`; integration role is canonical syscall-ID mapping for process record on RISC-V. Risks: regex parsing of `linux-record.h` is format-sensitive, duplicate XML numbers would overwrite earlier entries, and the exception handling is explicit and narrow.
