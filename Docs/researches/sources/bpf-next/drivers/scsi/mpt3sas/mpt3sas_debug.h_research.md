# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_debug.h

Source group: `group-003244-90103b9f3f4c`
Grouped report: `Docs/researches/groups/group-003244-90103b9f3f4c_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_debug.h`
- Purpose: compile-time logging flag definitions plus lightweight debug-print macros and frame-dump helpers used across the driver.
- Important symbols: per-topic logging bits such as `MPT_DEBUG_TM`, `MPT_DEBUG_IOCTL`, `MPT_DEBUG_REPLY`, `MPT_DEBUG_TRIGGER_DIAG`; `MPT_CHECK_LOGGING()` gates execution of logging expressions against `ioc->logging_level`; convenience macros (`dctlprintk`, `dtmprintk`, `dinitprintk`, etc.) standardize category checks.
- Inline helpers: `_debug_dump_mf()`, `_debug_dump_reply()`, and `_debug_dump_config()` dump arrays of little-endian dwords with fixed 8-word formatting, using `pr_info`.
- Dependencies: assumes `IOC->logging_level` exists on the adapter object; relies on kernel logging and endian helpers from the wider driver include graph.
- Integration role: `mpt3sas_ctl.c` uses these macros for conditional tracing of ioctl, task-management, and reset flows. The sysfs `logging_level` attribute in `mpt3sas_ctl.c` effectively configures this header’s behavior at runtime.
- Risks: debug helpers can expose raw request/reply/config contents in logs, which may leak device state or user-passed control payloads; macro names encode categories, but one macro (`dsastransport`) references `MPT_DEBUG_SAS_WIDE`, which is not defined in this visible header and therefore depends on outside definitions or may be stale.
- Study notes: the interesting part is not the helpers themselves but how call sites classify operations; grep by `dctlprintk`/`dtmprintk`/`_debug_dump_mf` to reconstruct diagnostic hot paths.
