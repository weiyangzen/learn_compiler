# Research: sources/bpf-next/drivers/reset/reset-scmi.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-scmi.c`
- Purpose: generic ARM SCMI reset controller adapter exposing SCMI reset domains through Linux reset-controller APIs.
- Key symbols: global `reset_ops` acquired from SCMI protocol, thin wrappers `scmi_reset_assert/deassert/reset()`, and `scmi_reset_probe()` setting `nr_resets` from `num_domains_get()`.
- Dependencies/integration: bound as an `scmi_driver` on `SCMI_PROTOCOL_RESET`; relies on firmware protocol handle rather than MMIO or DT-specific register descriptions.
- Risks/study notes: `reset_ops` is file-global rather than per-device, so multiple SCMI reset instances would share it; acceptable if protocol ops are invariant, but worth checking if multi-instance SCMI buses exist.
