# Research: sources/bpf-next/arch/riscv/include/uapi/asm/hwprobe.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/hwprobe.h`
Primary userspace hardware-probing ABI. It defines `struct riscv_hwprobe`, key IDs, large bitmaps for standard extensions and performance characteristics, vendor-specific keys, and the `RISCV_HWPROBE_WHICH_CPUS` flag. Integration role is modern capability discovery; risk is ABI permanence because keys/bit assignments are userspace-facing.
