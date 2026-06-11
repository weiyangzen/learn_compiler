# Research: sources/bpf-next/drivers/dca/dca-core.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dca/dca-core.c`
- Core service layer for Intel Direct Cache Access providers and requesters.
- Important symbols: domain/provider lists protected by `dca_lock`, notifier chain `dca_provider_chain`, requester APIs `dca_add_requester()` / `dca_remove_requester()`, tag APIs `dca3_get_tag()` / `dca_get_tag()`, and provider registration helpers.
- Dependencies / integration: providers expose `struct dca_ops`; consumers look up providers by PCI root complex domain. Sysfs creation/removal is delegated to `dca-sysfs.c`.
- Risks / study notes: domain logic assumes a small number of root complexes and contains IOAT v3.0-specific blocking behavior. Locking uses a raw spinlock across provider lookup and requester modification, so callbacks must be compatible with that context.
