# Research: sources/bpf-next/arch/powerpc/kernel/prom.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/prom.c`
Purpose: early PowerPC device-tree consumption after `prom_init()`, rebuilding memblock state, parsing `/chosen` and CPU nodes, and translating firmware feature bindings into kernel CPU/MMU feature flags.

Important symbols/configuration: `early_init_devtree()` is the main entry; `move_device_tree()` relocates the FDT if it conflicts with memory limits, initrd, or crashkernel; `early_init_dt_scan_cpus()` derives `boot_cpuid`, `boot_cpu_hwid`, SMT state, and per-CPU feature bits; `ibm_pa_features[]` and `ibm_pi_features[]` map firmware bitfields onto `cur_cpu_spec`; `early_init_dt_add_memory_arch()` and `early_reserve_mem()` shape memblock. Heavy `CONFIG_*` gating changes SLB, TM, pseries DRMEM, radix/hash MMU, relocatable boot, initrd, and crash dump paths.

Dependencies/integration: depends on generic OF/FDT helpers, memblock, PowerPC CPU feature tables, firmware-specific scanners (`rtas`, `opal`, ultravisor, fadump), and later MMU/SMP init. It consumes DT properties authored earlier by `prom_init.c`, especially `/chosen` properties like `linux,memory-limit`, `linux,tce-alloc-*`, initrd, and crashkernel metadata.

Risks: lots of early-boot global state mutation with ordering constraints; feature clearing logic in `scan_features()` is subtle; CPU/thread counting assumes DT CPU encoding matches SMP setup; `memory_limit` and memblock truncation can silently change usable RAM; bad DT properties can misconfigure SMT, boot CPU mapping, or reserved ranges.

Study notes: follow `early_init_devtree()` top-to-bottom as the boot sequence; compare DT properties written in `prom_init.c` with readers here; `cpu_to_chip_id()` caches per-core chip IDs via `threads_per_core`, so topology assumptions matter.
