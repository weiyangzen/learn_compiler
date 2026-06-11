# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/core.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/core.c`
Generic microcode framework that dispatches to Intel/AMD backends via `struct microcode_ops`, handles early command-line policy (`microcode=...`, `force_minrev`, `dis_ucode_ldr`), exposes sysfs, and implements the late-loading rendezvous protocol. Important pieces are `microcode_loader_disabled()`, `load_ucode_bsp()/ap()`, per-CPU `ucode_cpu_info[]`, and the `CONFIG_MICROCODE_LATE_LOADING` stop-machine/NMI choreography (`setup_cpus()`, `load_late_stop_cpus()`). Dependencies include CPU hotplug, syscore resume, firmware loading, NMI/APIC helpers, and vendor backends from `internal.h`. Study focus should be the late-load safety model: sibling coordination, offline-CPU handling, tainting on partial/unsafe updates, and the distinction between “new image found” vs “successfully applied.”
