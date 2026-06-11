# Research: sources/bpf-next/arch/riscv/kernel/smpboot.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/smpboot.c`
Handles CPU enumeration and secondary CPU bring-up. It parses CPU topology from ACPI MADT RINTC entries or device tree CPU nodes, fills `cpuid_to_hartid_map`, marks possible/present CPUs, and starts secondary harts through `cpu_ops`.

`setup_smp()` selects `cpu_set_ops()`, parses firmware CPU descriptions, and marks CPUs possible. Secondary start paths are `__cpu_up()` or `arch_cpuhp_kick_ap_alive()` depending on `CONFIG_HOTPLUG_PARALLEL`. `smp_callin()` is the C entry for secondaries: it validates vector VLEN homogeneity early, grabs `init_mm`, syncs CPU hotplug state, enables IPIs, marks the CPU online, flushes local icache/TLB, and drops into `cpu_startup_entry()`.

Integration role is between firmware CPU discovery and the generic hotplug/scheduler stack. Risks include dependence on `riscv_v_setup_vsize()` for SMP vector compatibility and hard `BUG_ON` when the boot CPU is not discovered in firmware data.
