# Research: sources/bpf-next/drivers/cxl/core/ras.c

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/ras.c`
- Purpose: common CXL RAS / AER handling for protocol errors, CPER-fed deferred work, and memdev / dport / port RAS register mapping.
- Important symbols/configuration: `cxl_cper_handle_prot_err()` classifies protocol errors as port-side or memdev-side; `cxl_handle_cor_ras()` and `cxl_handle_ras()` read, trace, and clear correctable / uncorrectable status; `cxl_error_detected()` and `cxl_cor_error_detected()` are PCI recovery hooks.
- Dependencies: PCI AER, CPER event queue helpers (`cxl_cper_*`), tracepoints from `trace.h`, and register mapping from `regs.c`.
- Integration role: translates hardware/firmware error records into CXL trace events and decides when a memdev driver should be detached or reset.
- Risks: behavior depends on `dev->driver` still being bound; status is masked by device-programmed masks, so misconfigured masks can hide faults; `cxl_error_detected()` may release the memdev driver on fatal or frozen conditions.
- Study notes: compare the two paths for error origin handling: CPER asynchronous reporting vs direct PCI error callbacks; `devm_cxl_dport_rch_ras_setup()` is the RCH-specific bridge into `ras_rch.c`.
