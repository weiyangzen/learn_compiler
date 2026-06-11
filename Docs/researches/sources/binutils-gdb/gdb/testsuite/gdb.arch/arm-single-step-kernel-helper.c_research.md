# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-single-step-kernel-helper.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-single-step-kernel-helper.c`
Exercises ARM kernel user helper pages. It reads the helper version from fixed address `0xffff0ffc`, defines `kernel_user_get_tls` as a function pointer at `0xffff0fe0`, and calls it in a loop. Integration role is checking GDB single-stepping across kernel helper veneers mapped into user space. Risk is strict Linux/ARM ABI dependence on those helper addresses existing.
