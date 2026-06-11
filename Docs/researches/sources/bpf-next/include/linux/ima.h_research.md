# Research: sources/bpf-next/include/linux/ima.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/ima.h`
Purpose: exported interface for Integrity Measurement Architecture services.  
Important symbols: hash helpers, critical-data measurement, kexec integration hooks, boot-parameter appraisal parsing, and policy/appraisal capability queries.  
Dependencies/integration: heavily Kconfig-gated (`CONFIG_IMA*`, `CONFIG_HAVE_IMA_KEXEC`, trusted keyring, secure boot); fallback stubs return `-EOPNOTSUPP`, `-ENOENT`, false, or no-op.  
Risks/study notes: callers must treat these APIs as optional features and handle stub behavior cleanly; the header mixes measurement, appraisal, and kexec concerns.
