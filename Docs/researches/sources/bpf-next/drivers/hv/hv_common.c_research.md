# Research: sources/bpf-next/drivers/hv/hv_common.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_common.c`
- Purpose: architecture-neutral Hyper-V support built into the kernel image: global partition state, panic/crash reporting, per-CPU hypercall buffers, extended capability query, RNG seeding from ACPI `OEM0`, and default weak hooks for arch-specific or confidential-VM behavior.
- Key symbols/config: globals `hv_current_partition_id`, `hv_curr_partition_type`, `ms_hyperv`, `hv_vp_index`, `hyperv_pcpu_input_arg/output_arg`; sysctl `kernel/hyperv_record_panic_msg`; init/cleanup `hv_common_init()`, `hv_common_free()`, `hv_common_cpu_init()`, `hv_common_cpu_die()`; `hv_query_ext_cap()`, `hv_identify_partition_type()`, `hv_result_to_errno()/to_string()`.
- Dependencies/integration/risk/study notes: bridges arch code and drivers/hv users via exported globals and weak functions; panic-path behavior is nuanced because kmsg dumping and crash MSRs are conditionally combined; CPU init must manage decrypted hypercall pages carefully in isolated VMs, and the extended-capability cache is intentionally static and one-shot.
