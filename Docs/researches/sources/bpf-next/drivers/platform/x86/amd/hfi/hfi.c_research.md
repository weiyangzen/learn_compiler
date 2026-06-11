# Research: sources/bpf-next/drivers/platform/x86/amd/hfi/hfi.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hfi/hfi.c`
- Purpose: AMD HFI runtime driver that parses a PCC/PCCT shared-memory ranking table, maps APIC IDs to CPUs, programs workload-class MSRs, and feeds scheduler priorities.
- Key symbols/config: `struct amd_shmem_info` describes firmware-shared ranking data; per-CPU `struct amd_hfi_cpuinfo` stores APIC ID, class count, IPCC scores, and perf/efficiency values; `AMD_HETERO_CPUID_27` is used to size class arrays; debugfs file `class_capabilities` dumps parsed classes.
- Dependencies/integration: depends on ACPI PCCT/PCC, CPPC-related headers, per-CPU storage, CPU hotplug (`cpuhp_setup_state`), scheduler hooks `sched_set_itmt_support()`/`sched_set_itmt_core_prio()`, and AMD feature bits `X86_FEATURE_AMD_HTR_CORES` plus `X86_FEATURE_AMD_WORKLOAD_CLASS`.
- Risks/study notes: metadata parsing is dense and index math in `amd_hfi_fill_metadata()` is the main area to scrutinize; driver registers a synthetic `platform_device` in init before the platform driver; cleanup only removes debugfs, so hotplug state lifetime is worth checking elsewhere; failure conditions often abort before partial state rollback beyond devm-managed allocations.
