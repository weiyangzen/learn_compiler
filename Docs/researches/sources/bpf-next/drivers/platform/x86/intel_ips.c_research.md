# Research: sources/bpf-next/drivers/platform/x86/intel_ips.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel_ips.c`
Purpose: legacy Intel Intelligent Power Sharing driver coordinating CPU and GPU turbo/power clamps on Westmere-era platforms using thermal PCI registers, MSRs, and optional i915 hooks. Important symbols: massive register/MSR map, `ips_driver`, monitor/adjust kthreads, `ips_cpu_raise()/lower()`, `ips_gpu_raise()/lower()`, `update_turbo_limits()`, DMI blacklist, and exported `ips_link_to_i915_driver()` for late i915 attachment. Dependencies/integration: PCI driver for thermal sensor device `0x3b32`, uses MSRs, IO-mapped thermal registers, interrupt handling, debugfs, and runtime symbol lookup into i915 (`symbol_get()` family) for GPU-side control. Risks/study notes: the file contains obvious legacy quirks and likely bugs, including `get_cpu_power()` always returning `0`, `read_mgtv()` intentionally returning `0`, and CPU turbo being forcibly disabled in `update_turbo_limits()` and IRQ updates; the algorithmic intent is clear, but current behavior appears intentionally neutered or stale.
