# Research: sources/bpf-next/arch/riscv/kernel/setup.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/setup.c`
Primary architecture setup flow. It parses the DTB, initializes `init_mm`, early ioremap, SBI, ACPI/EFI, paging, mem/resources, SMP topology, ISA capabilities, alternatives, runtime signal environment, and spinlock mode selection.

Important boot-state symbols include `hart_lottery`, `boot_cpu_hartid`, the kernel image resource descriptors, and `standard_resources`. `init_resources()` builds the `/proc/iomem` tree from memblock memory/reserved regions plus kernel segments, while `reserve_memblock_reserved_regions()` later splits standard RAM resources around reserved ranges. `riscv_spinlock_init()` chooses ticket vs queued spinlocks based on config and ISA extensions (`Zabha`, `Zacas`, `Ziccrse`), using static key `qspinlock_key`.

Integration role is arch boot orchestration. Risks are resource-tree consistency and init sequencing: errors in resource insertion cause a full child-resource release fallback, and features like ACPI vs DT, KASAN, SMP, and ZBB fast-paths are all conditioned here.
