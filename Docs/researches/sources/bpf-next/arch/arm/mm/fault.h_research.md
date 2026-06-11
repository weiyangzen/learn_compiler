# Research: sources/bpf-next/arch/arm/mm/fault.h

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/fault.h`
Purpose: shared fault-status decoding helpers and abort-handler declarations. Important symbols/config: Linux-private flag bits `FSR_LNX_PF`, `FSR_CM`, `FSR_WRITE`; LPAE vs non-LPAE `fsr_fs()`, `is_translation_fault()`, and `is_permission_fault()` with different masks/encodings; declarations for `do_DataAbort()` and `do_PrefetchAbort()`. Integration/risk/study notes: small header, but it normalizes two different ARM fault-status encodings for the rest of the fault subsystem; study it before reading `fault.c` or `fsr-*level.c`.
