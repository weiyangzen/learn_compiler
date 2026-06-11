# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_vf_mig.c

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_vf_mig.c`
Purpose: implements Gen4 VF live-migration state save/load, including setup/config compatibility checks, PF/VF misc CSR state, ETR bank state, drain/resume sequencing, and SLA/capability validation. Important symbols: `adf_gen4_vfmig_*` lifecycle ops, `struct mig_user_sla`, cap/version check helpers, `adf_mstate_mgr` section add/lookup flows, and exported `adf_gen4_init_vf_mig_ops()`. Dependencies: migration state manager APIs, bank save/restore callbacks, PF/VF info and migration locks, rate-limiting SLA queries, Gen4 bank drain/quiesce helpers, and PFVF compatibility checking. Integration role: serializes enough VF-visible state for migration while enforcing destination compatibility on capabilities, service map, extended DC caps, VF protocol version, and RL budgets. Risks/study notes: logic is state-machine heavy and section-ID driven; partial `load_setup` supports streaming/fragmented arrival; saving misc registers waits on `pfvf_mig_lock` with timeout, so lock contention can block migration.
