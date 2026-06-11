# Research: sources/bpf-next/arch/x86/coco/sev/noinstr.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/sev/noinstr.c`
Purpose: `noinstr`-safe SEV support for nested exception/NMI handling and protected GHCB acquisition/release.

Important symbols/configuration: `on_vc_stack()`, `__sev_es_ist_enter()/exit()` adjust the VC IST slot when NMI interrupts `#VC` entry; `__sev_es_nmi_complete()` issues `SVM_VMGEXIT_NMI_COMPLETE`; `__sev_get_ghcb()` / `__sev_put_ghcb()` manage per-CPU GHCB ownership and backup/restore for nested `#VC`.

Dependencies: `cpu_entry_area` IST helpers, GHCB helpers from `internal.h`, `sev_cfg.ghcbs_initialized`, `boot_ghcb`, and `VMGEXIT`.

Integration role: this is the core reentrancy/safety layer that makes runtime GHCB usage workable in NMI and nested exception scenarios without instrumentation.

Risks: if both main and backup GHCB are active, the code panics after marking them inactive. Correctness depends on callers disabling interrupts around GHCB ownership and on IST manipulation being perfectly paired.

Study notes: the essential model is “one per-CPU GHCB plus one backup page”; follow the `ghcb_active` and `backup_ghcb_active` state transitions carefully.
