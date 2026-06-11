# Research: sources/bpf-next/arch/riscv/include/asm/vendor_extensions/mips_hwprobe.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/mips_hwprobe.h`
MIPS vendor hwprobe hook declaration/stub. If the config is enabled it declares `hwprobe_isa_vendor_ext_mips_0`, otherwise it zeroes `pair->value`. Integration role is userspace capability reporting.
