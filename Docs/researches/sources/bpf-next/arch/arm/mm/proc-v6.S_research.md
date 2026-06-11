# Research: sources/bpf-next/arch/arm/mm/proc-v6.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-v6.S`
- Purpose: Generic ARMv6 processor shell covering MMU switch, PTE encoding, cache setup, idle/reset, and suspend.
- Key symbols/config: `cpu_v6_switch_mm`, `cpu_v6_set_pte_ext`, `__v6_setup`, `v6_crval`, `cpu_v6_do_suspend/resume`; TTB/PMD flags differ for `ALT_SMP` vs `ALT_UP`, and `CONFIG_PID_IN_CONTEXTIDR` affects context-ID composition.
- Dependencies/integration: Includes `proc-macros.S` for `armv6_mt_table`/`armv6_set_pte_ext`; proc-info wires in `v6wbi_tlb_fns`, `v6_user_fns`, `v6_cache_fns`, and `v6_pabort`.
- Risks/study notes: `__v6_setup` is the generic bring-up path and includes erratum-specific logic (`CONFIG_ARM_ERRATA_364296`). It is the pivot point from architecture-neutral boot code into ARMv6-specific MMU state.
