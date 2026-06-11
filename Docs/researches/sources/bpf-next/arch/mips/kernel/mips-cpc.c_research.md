# Research: sources/bpf-next/arch/mips/kernel/mips-cpc.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/mips-cpc.c`
Purpose: support for the MIPS Cluster Power Controller: discovery, enablement, MMIO mapping, and other-core access locking.

Key symbols/configuration: global `mips_cpc_base`, default DT-based base lookup `mips_cpc_default_phys_base()`, internal `mips_cpc_phys_base()`, `mips_cpc_probe()`, `mips_cpc_lock_other()`/`unlock_other()`.

Dependencies/integration: layered on top of CM presence/state, GCR CPC status/base registers, DT address lookup, and per-CPU locks. CM revision >= 3 delegates locking to the CM path instead of CPC-local locking.

Risks/study notes: probe both discovers and enables CPC if not already enabled. Older CM revisions require explicit preemption-disabled per-core locking around `CPC_Cx_OTHER` redirection.
