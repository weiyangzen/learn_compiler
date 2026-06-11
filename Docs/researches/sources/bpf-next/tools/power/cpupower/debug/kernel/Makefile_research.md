# Research: sources/bpf-next/tools/power/cpupower/debug/kernel/Makefile

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/debug/kernel/Makefile`
Purpose: out-of-tree-ish kernel module build wrapper for cpufreq debug modules.

Important symbols/configuration: points `KDIR` to running-kernel build tree; conditionally builds `cpufreq-test_tsc.o` when `CONFIG_X86_TSC` is `y`; `install` copies modules to `/lib/modules/$(uname -r)/cpufrequtils/` and runs `depmod`.

Dependencies: kernel build tree and module toolchain.

Integration role: developer-only kernel-side instrumentation companion to user-space debug tools.

Risks/study notes: depends on build-time `CONFIG_X86_TSC` visibility in make environment; install path is custom, not standard extras.
