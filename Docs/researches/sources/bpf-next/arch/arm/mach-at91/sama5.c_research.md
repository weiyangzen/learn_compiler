# Research: sources/bpf-next/arch/arm/mach-at91/sama5.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/sama5.c`
- Purpose and role: machine descriptors for SAMA5-class SoCs plus secure-cache setup for SAMA5D2.
- Key symbols/config: `sama5_secure_cache_init()` calls `sam_secure_init()` and replaces `outer_cache.write_sec` with a no-op when OP-TEE is present; DT machines route to `sama5_pm_init` or `sama5d2_pm_init`.
- Dependencies, risks, study notes: intentionally avoids reprogramming L2C310 secure registers under OP-TEE. Important integration point between firmware ownership and Linux outer-cache hooks.
