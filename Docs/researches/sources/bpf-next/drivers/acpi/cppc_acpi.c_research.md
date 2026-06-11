# Research: sources/bpf-next/drivers/acpi/cppc_acpi.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/cppc_acpi.c`
- Large CPPC backend for cpufreq/performance control: parses per-CPU `_CPC` and `_PSD`, supports PCC/SystemMemory/SystemIO/FFH register access, exposes per-CPU sysfs data, and exports the public get/set APIs used by higher-level frequency/performance code.
- Important symbols are `struct cppc_pcc_data`, per-CPU `cpc_desc_ptr`, `send_pcc_cmd()` plus PCC batching/ownership logic, `acpi_cppc_processor_probe()`, `cpc_read()/cpc_write()`, and exported helpers like `cppc_get_perf_caps()`, `cppc_set_perf()`, `cppc_set_epp()`, `cppc_perf_to_khz()`.
- Integration/risk notes: this file depends on ACPI `_OSC` capability acks from `bus.c`, PCC mailbox infrastructure, and CPU topology/cpufreq; the most delicate area is PCC concurrency and batching, and `cppc_set_perf()` visibly ignores `cpc_write()` return values for individual register writes before ringing the doorbell, which is a notable correctness risk.
