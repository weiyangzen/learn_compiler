# Research: sources/bpf-next/kernel/power/em_netlink.h

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/em_netlink.h`
- Purpose: small abstraction layer for EM netlink helpers, with stubs when EM or networking is disabled.
- Important symbols: `for_each_em_perf_domain()`, `em_perf_domain_get_by_id()`, `em_notify_pd_created/deleted/updated()`.
- Configuration: real declarations exist only under `CONFIG_ENERGY_MODEL && CONFIG_NET`; otherwise inline stubs return `-EINVAL`/`NULL` or no-op.
- Integration role: keeps `energy_model.c` and other users buildable without scattering config ifdefs.
- Study notes: the stubs intentionally degrade functionality rather than emulate it, so callers must tolerate disabled netlink support.
