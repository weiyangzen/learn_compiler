# Research: sources/bpf-next/arch/x86/boot/compressed/sev.h

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/sev.h`
Small compressed-boot SEV header exposing `snp_accept_memory()`, `sev_get_status()`, `early_is_sevsnp_guest()`, and inline GHCB MSR accessors when `CONFIG_AMD_MEM_ENCRYPT` is enabled, otherwise stubbing them out. Its role is to isolate compressed code from broader SEV internals; the main note is that GHCB MSR access is treated as a primitive ABI even this early.
