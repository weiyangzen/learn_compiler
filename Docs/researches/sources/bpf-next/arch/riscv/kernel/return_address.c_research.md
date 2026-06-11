# Research: sources/bpf-next/arch/riscv/kernel/return_address.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/return_address.c`
Implements `return_address(level)` using the generic RISC-V stack walker. It defines `save_return_addr()` callback that decrements a logical level counter and captures the PC once the desired frame is reached.

The function adds `3` to the requested level before walking, which compensates for internal helper frames. It is exported GPL-only and marked `NOKPROBE_SYMBOL` along with the callback to keep kprobes away from stack-unwind internals. Risk is tight dependence on current unwinder conventions; the `+3` skip count is implementation-sensitive.
