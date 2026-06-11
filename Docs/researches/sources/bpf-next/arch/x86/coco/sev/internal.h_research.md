# Research: sources/bpf-next/arch/x86/coco/sev/internal.h

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/sev/internal.h`
Purpose: internal SEV/SNP/SVSM interface contract for the `arch/x86/coco/sev/` subtree.

Important symbols/configuration: `struct sev_es_runtime_data` defines per-CPU GHCB state, backup GHCB for nested `#VC`/NMI cases, and cached `dr7`; `struct ghcb_state` carries temporary backup context; exported per-CPU declarations (`runtime_data`, `sev_vmsa`, `svsm_caa`, `svsm_caa_pa`); helpers for GHCB MSR read/write, SVSM CAA selection, and fatal `pvalidate` termination.

Dependencies: relies on types/constants from `asm/sev.h` and other x86 headers included by consumers; exposes cross-file entry points such as `__sev_get_ghcb()`, `verify_exception_info()`, `svsm_perform_call_protocol()`, and `snp_cpuid_get_table()`.

Integration role: centralizes the non-UAPI shared definitions so `core.c`, `noinstr.c`, `svsm.c`, and `vc-handle.c` can share ABI-sensitive helpers and per-CPU layout.

Risks: `sev_es_runtime_data` layout is ABI-relevant to assembly/noinstr paths, especially `ghcb_page` page alignment and nested-handler semantics. `__pval_terminate()` hard-fails on any unexpected validation result, so callers must supply accurate context.

Study notes: read this first when mapping cross-file dependencies; it tells you which state is global/per-CPU and which helpers are expected to be callable in early boot or `noinstr` contexts.
