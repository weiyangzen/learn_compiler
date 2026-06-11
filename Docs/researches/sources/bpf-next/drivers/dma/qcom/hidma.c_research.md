# Research: sources/bpf-next/drivers/dma/qcom/hidma.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma.c`
- Purpose: Qualcomm HIDMA DMAEngine front-end exposing memcpy/memset channels over a lower-level HIDMA ring/IRQ engine.
- Important symbols/configuration: module param `nr_desc_prm`; `enum hidma_cap` gates MSI and identity register layout; descriptor state lives in `struct hidma_desc` lists `free/prepared/queued/active/completed`; runtime PM autosuspend timeout is `2000 ms`.
- Dependencies: `hidma.h` low-level API (`hidma_ll_*`), DMAEngine cookie/callback helpers, ACPI/device properties, runtime PM, optional generic MSI.
- Integration role: `hidma_probe()` maps TRCA/EVCA windows, initializes low-level engine, creates a single DMAEngine channel with memcpy/memset capabilities, optionally installs MSI IRQs, and exposes debugfs/sysfs helpers. Submit path is `prep -> tx_submit -> issue_pending -> hidma_ll_queue_request/start`; completion returns through low-level callbacks into `hidma_callback()` and `hidma_process_completed()`.
- Risks: only one channel is initialized in this file despite hardware descriptor pools being multi-entry; PM references are taken per submitted/running descriptor, so imbalance bugs would be costly; terminate/pause/resume rely on low-level disable/enable semantics and may still allow an in-flight completion.
- Study notes: success vs failure is tracked with `last_success` plus cookie wraparound logic (`hidma_txn_is_success()`), because `dma_cookie_status()` alone cannot distinguish aborted-complete cookies; MSI setup writes the MSI message into EVCA registers through `hidma_write_msi_msg()`.
