# Research: sources/bpf-next/include/linux/stop_machine.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/stop_machine.h`
Purpose: declares the kernel’s CPU-stop and full `stop_machine()` synchronization API for running non-sleeping callbacks while monopolizing one or more CPUs. Important symbols/config: `cpu_stop_fn_t`, `struct cpu_stop_work`, `stop_one_cpu*()`, `stop_machine*()`, with `CONFIG_SMP` and `CONFIG_HOTPLUG_CPU` selecting real APIs vs local inline fallbacks. Dependencies/integration: ties into CPU hotplug, preemption/IRQ control, cpumasks, and workqueues in the non-SMP case. Risks/study notes: this is intentionally “insanely heavy”; callers must not sleep, `*_cpuslocked` variants require an existing `cpus_read_lock()`, and return values may come from an arbitrary failing callback among multiple CPUs.
