# Research: sources/bpf-next/arch/riscv/kernel/vendor_extensions/thead_hwprobe.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vendor_extensions/thead_hwprobe.c`
Hwprobe exposure for T-Head vendor extensions. `hwprobe_isa_vendor_ext_thead_0()` publishes `XTHEADVECTOR` support through the common macro machinery.

Integration role is the T-Head-specific reporting hook used by `sys_hwprobe.c`.
