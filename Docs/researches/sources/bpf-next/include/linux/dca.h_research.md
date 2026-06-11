# Research: sources/bpf-next/include/linux/dca.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/dca.h`
- Purpose: API for DCA (Direct Cache Access) providers and requesters.
- Important symbols/config: notifier registration; provider/domain structs; `struct dca_ops` with requester add/remove, CPU tag lookup, and device-managed query; provider allocation/registration helpers; requester API `dca_add_requester`, `dca_remove_requester`, `dca_get_tag`, `dca3_get_tag`.
- Dependencies/integration: PCI-centric (`struct pci_bus`) cache-hinting framework used by capable devices/providers; sysfs support is exposed through internal helper declarations.
- Risks/study notes: API is callback-heavy and topology-sensitive. `dca_priv()` relies on extra private bytes being laid out directly after `struct dca_provider`, so allocation size discipline matters. `DCA_GET_TAG_TWO_ARGS` suggests compatibility handling in callers.
