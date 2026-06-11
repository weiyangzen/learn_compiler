# Research: sources/bpf-next/drivers/net/ipa/gsi_reg.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi_reg.c`
- Purpose: Version-aware register-table selection and `gsi` MMIO mapping/unmapping.
- Important symbols/configuration: `gsi_reg_id_valid()`, `gsi_reg()`, `gsi_regs()`, `gsi_reg_init()`, and `gsi_reg_exit()`. The version switch maps IPA versions onto one of several `struct regs` tables, reusing tables across compatible revisions.
- Dependencies/integration: Uses `gsi_reg.h` register IDs and external `gsi_regs_v*` definitions; called early from `gsi_init()` before any MMIO access in `gsi.c`.
- Risks: Register validity is enforced only by `WARN()` plus `NULL` return, so callers assume correct version gating; version grouping is explicit and must be updated when new IPA variants reuse or diverge from existing register layouts.
- Study notes: The important architectural point is that IPA version selects the GSI register schema, not just feature flags; v4.2 reuses `gsi_regs_v4_0`, v5.0/5.2/5.5 reuse `gsi_regs_v5_0`.
