# Research: sources/bpf-next/arch/s390/kernel/processor.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/processor.c`
Purpose: manages CPU identification, MHz/facility discovery, `/proc/cpuinfo` reporting, ELF hwcap/platform strings, and a few machine-wide synchronization helpers.

- Per-CPU state is `struct cpu_info { cpu_mhz_dynamic, cpu_mhz_static, cpuid }`. `cpu_detect_mhz_feature()` and `update_cpu_mhz()` use `__ecag()` facility 34 to populate MHz data.
- `stop_machine_yield()` opportunistically yields to preempted vCPUs during stop-machine loops; `text_poke_sync*()` uses `sync_core()` on all CPUs after text patching.
- `cpu_init()` fills per-CPU `cpuid`, optionally MHz, then binds the boot/init mm as active for the current task.
- `setup_hwcaps()` derives `elf_hwcap` bits from individual s390 facilities and machine features; `setup_elf_platform()` maps `cpu_id.machine` to strings like `z14`, `z15`, `z16`, `z17`, defaulting to `z10`.
- `/proc/cpuinfo` output is composed from `show_cpu_summary()`, `show_facilities()`, topology info, CPU IDs, and optional MHz fields using seq_file iteration over online CPUs.
- Integration role: exports the user-visible CPU capability ABI (`AT_HWCAP`, `ELF_PLATFORM`) and feeds other arch code with cached `cpuid`/MHz.
- Risks: feature exposure is table-driven and must stay aligned with actual facility meanings; platform naming is machine-ID exact-match, so newer machines need explicit additions.
