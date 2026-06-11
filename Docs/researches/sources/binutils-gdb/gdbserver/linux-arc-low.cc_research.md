# Research: sources/binutils-gdb/gdbserver/linux-arc-low.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-arc-low.cc`
- Linux ARC backend implementing target description setup, breakpoint encoding/detection, ptrace regset marshaling, and TLS lookup for `libthread_db`.
- Important pieces: `arc_target` overrides for PC and breakpoint support, singleton tdesc builder `arc_linux_read_description()`, `arc_fill_gregset`/`arc_store_gregset` based on `user_regs_struct`, optional ARCv2 extra regset (`NT_ARC_V2`) for `r30/r58/r59`, and `ps_get_thread_area`.
- Depends on ARC architecture description code, Linux ptrace/user-reg structs from `<linux/elf.h>`, `linux-low.h`, and target-description helpers.
- Integration role: exposes `arc_regs_info` and `the_linux_target` for ARC gdbserver builds, translating between GDB register names and Linux ARC ABI v3/v4 kernel regsets.
- Risks/study notes: the little-endian `arc_linux_trap_s` initializer appears suspicious because it uses `&& 0xFF` instead of `& 0xFF`; comments say endianness handling is intentional, so this line is worth close review. The gregset mapping is by register name instead of offsets, which is slower but resilient to struct layout changes.
