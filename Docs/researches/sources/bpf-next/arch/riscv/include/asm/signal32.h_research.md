# Research: sources/bpf-next/arch/riscv/include/asm/signal32.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/signal32.h`
Compat signal-frame hook declaration. If `CONFIG_COMPAT` is enabled it declares `compat_setup_rt_frame`, otherwise it provides a stub returning `-1`. Integration role is simple feature gating for 32-bit-on-64-bit signal setup.
