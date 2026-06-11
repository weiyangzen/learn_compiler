# Research: sources/bpf-next/arch/x86/kernel/cpu/Makefile

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/Makefile`
- Purpose: build recipe for x86 CPU feature/topology/quirk code and related subdirectories.
- Important symbols/configuration: `obj-y` lists for common CPU files, conditional additions for Intel/AMD/Hygon/etc., sanitizer/tracing exclusions for `common.o` and `perf_event.o`, generated target `capflags.c`.
- Dependencies: Kconfig symbols such as `CONFIG_X86_LOCAL_APIC`, `CONFIG_CPU_SUP_INTEL`, `CONFIG_AMD_NB`, `CONFIG_MICROCODE`, `CONFIG_X86_CPU_RESCTRL`, and script `mkcapflags.sh` driven from `cpufeatures.h` and `vmxfeatures.h`.
- Integration role: controls which vendor/hypervisor/feature support units are built into the x86 CPU subsystem and ensures fragile early-boot objects avoid tracing/sanitizer instrumentation.
- Risks: the sanitizer/tracer exclusions document known boot hangs if instrumentation leaks into early CPU boot paths; generated `capflags.c` is a build-time ABI between feature headers and proc/sysfs-style exposure.
- Study notes: this file reveals subsystem composition and which sources are considered too timing-sensitive for tracing or sanitizers.
