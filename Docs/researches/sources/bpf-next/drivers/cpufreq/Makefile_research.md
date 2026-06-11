# Research: sources/bpf-next/drivers/cpufreq/Makefile

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/cpufreq/Makefile`
Purpose: build manifest for cpufreq objects, governors, traces, and platform/arch drivers. Important details are `obj-$(CONFIG_...)` mappings, the composite `amd_pstate-y` object list, per-object include flags for trace users, and comments documenting x86 link-order requirements. Dependencies are Kconfig symbols from `drivers/cpufreq/Kconfig` and sub-objects such as `amd-pstate-trace.o`. Integration role: controls which cpufreq code lands in the kernel and in what link grouping/order. Risks/study notes: x86 driver order is intentional to preserve fallback behavior around firmware quirks; `CPU_FREQ_GOV_COMMON` vs `CPU_FREQ_GOV_ATTR_SET` split matters for governor helper object inclusion.
