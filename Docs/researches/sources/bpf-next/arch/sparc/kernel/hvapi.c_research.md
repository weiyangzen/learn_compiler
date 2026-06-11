# Research: sources/bpf-next/arch/sparc/kernel/hvapi.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/hvapi.c`
Purpose: negotiated hypervisor API-version registry with reference counting. Important symbols: `struct api_info`, `api_table[]`, `FLAG_PRE_API`, `sun4v_hvapi_register()`, `sun4v_hvapi_unregister()`, `sun4v_hvapi_get()`, `sun4v_hvapi_init()`. Dependencies: `sun4v_set_version()`, `sun4v_get_version()`, PROM halt/printf for fatal boot failure. Integration role: centralizes per-group version negotiation so other subsystems can safely assume an active API contract. Risks/study notes: refcounting is coarse per API group, not per version consumer; pre-API fallback silently aliases unsupported groups to version 1.0 when flagged.
