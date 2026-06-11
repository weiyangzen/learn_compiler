# Research: sources/bpf-next/arch/microblaze/kernel/vmlinux.lds.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/vmlinux.lds.S`
Architecture linker script controlling kernel virtual/physical layout, DT blob reservation, small-data anchors, percpu placement, init/IVT sections, BSS, and exported symbols like `microblaze_start`, `_fdt_start`, `_KERNEL_SDA_BASE_`, and `__ivt_start`. This is binary-format critical and tightly coupled to early assembly, MMU setup, and ABI assumptions around `.sdata/.sbss`.
