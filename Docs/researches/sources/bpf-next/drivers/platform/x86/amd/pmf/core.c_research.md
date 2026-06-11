# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/core.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/core.c`
- Purpose: main PMF device driver that discovers SMU MMIO, initializes ACPI/feature layers, manages metrics-table polling, handles power-source notifications, and exposes PMF NPU metrics export.
- Key symbols/config: `amd_pmf_send_cmd()` is the PMF SMU mailbox helper; `amd_pmf_init_metrics_table()` allocates a DRAM buffer and schedules periodic `amd_pmf_get_metrics()` work; module params `metrics_table_loop_ms`, `force_load`, and `smart_pc_support` steer sampling and feature enablement.
- Dependencies/integration: ACPI IDs select supported platforms; root PCI device and SMN registers provide the PMF base address; `apmf_acpi_init()`, `amd_pmf_init_sps()`, `amd_pmf_init_auto_mode()`, `amd_pmf_init_cnqf()`, and Smart PC init are orchestrated here; suspend/resume reprogram DRAM buffer addresses and heartbeat events.
- Risks/study notes: feature enablement is layered and mutually influential, especially Smart PC vs Auto Mode/CnQF; metrics polling mutates shared state under `update_mutex`; PMF exports `amd_pmf_get_npu_data()` to other kernel consumers and depends on CPU-specific metrics-table layout.
