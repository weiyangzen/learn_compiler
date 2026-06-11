# Research: sources/bpf-next/drivers/crypto/nx/nx-common-powernv.c

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx-common-powernv.c`
Purpose: PowerNV backend for NX 842 compression, supporting both older `icswx` submission and newer VAS copy/paste transport. Important symbols: aligned `struct nx842_workmem`, DDE/DDL builders, `wait_for_csb()` completion-code decoder, `nx842_exec_icswx()`, `nx842_exec_vas()`, per-chip/per-CPU VAS window setup, device-tree/VAS probing helpers, and module init/exit that register a `scomp_alg`. Dependencies/integration: consumes the generic `nx842_driver` interface from `nx-842.c`, low-level Power headers (`icswx`, `vas`, `opal`), device tree nodes for NX FIFO configuration, and optionally registers a userspace VAS API for GZIP. Risks/study notes: buffer alignment and page-splitting rules are enforced before hardware submission; per-CPU TX windows assume no CPU hotplug on powernv; exit logic checks `if (!nx842_ct) vas_unregister_api_powernv();`, which is worth scrutiny because init uses the VAS path when coprocessors were found rather than when `nx842_ct` is zero.
