# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.c

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.c`
- Purpose: central hardware error handling and logging for NIC and RoCE blocks, including interrupt enable/disable, RAS/MSI-X error query/clear flows, reset escalation, per-module register dumps, and VF-specific queue fault recovery.
- Important symbols: many static `hclge_hw_error[]` tables map status bits to log strings and reset levels; `hclge_config_nic_hw_error()` enables/disables block interrupt reporting; `hclge_handle_hw_ras_error()` and `hclge_handle_hw_msix_error()` are the main runtime handlers; `hclge_handle_error_info_log()` parses aggregate firmware-provided error logs.
- Dependencies: `hclge_err.h`, debugfs helper `hclge_dbg_cmd_send()`, command helpers from the common command layer, many device capability/version checks, reset/VF helpers (`hclge_inform_reset_assert_to_vf`, `hclge_inform_vf_reset`, `hclge_reset_tqp`), and kernel timing/FIFO utilities.
- Integration role: this file is the PF’s fault-management core. It converts raw hardware status into logs plus `ae_dev->hw_err_reset_req` bit requests, which higher-level recovery logic can act on.
- Design pattern: query status BD counts first, allocate descriptor arrays sized by firmware, query status, decode via table-driven mappings, request resets, then clear hardware state. Separate paths exist for HNS RAS, HNS MSI-X, RoCEE RAS, MAC tunnel interrupts, and firmware-provided consolidated error records.
- Risks: very stateful and hardware-version-sensitive. A wrong mask, descriptor index, or clear opcode can either miss serious faults or clear evidence prematurely. Several handlers continue after partial failures, so recovery semantics depend on accumulated reset bits and later orchestration.
- VF fault handling: `hclge_handle_vf_queue_err_ras()` can isolate VF-caused queue errors using a returned bitmap and trigger per-VF recovery instead of PF/global reset when supported.
- Study notes: read in layers: first interrupt configuration functions, then RAS/MSI-X query/clear handlers, then consolidated error-log parsing, then VF-fault recovery. The static error tables are the semantic map for nearly all later logic.
