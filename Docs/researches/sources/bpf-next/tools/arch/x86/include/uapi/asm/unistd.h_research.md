# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/unistd.h`
- Dispatch header selecting `unistd_32.h`, `unistd_x32.h`, or `unistd_64.h` based on build model, and defines `__X32_SYSCALL_BIT`.
- Integration role is tools-side syscall-number compatibility across x86 ABIs. Study note: the comment explains why `__X32_SYSCALL_BIT` is intentionally typed like an `int`-ish constant.
