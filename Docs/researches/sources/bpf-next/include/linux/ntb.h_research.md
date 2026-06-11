# Research: sources/bpf-next/include/linux/ntb.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/ntb.h`
- Purpose: main public API for the PCIe Non-Transparent Bridge subsystem, covering device registration, client binding, link/memory-window/doorbell/scratchpad/message operations, and optional MSI support.
- Important symbols/config: topology/speed/width enums; `struct ntb_client_ops`, `ntb_ctx_ops`, and very large `struct ntb_dev_ops`; `struct ntb_client` and `struct ntb_dev`; validation helpers `*_ops_is_valid()`; inline wrappers implement defaults/fallbacks for optional ops; `CONFIG_NTB_MSI` gates MSI helpers/stubs.
- Dependencies/integration: depends on core device/PCI/interrupt infrastructure and provides a stable contract between NTB hardware drivers and upper-layer NTB clients.
- Risks/study notes: many wrappers silently return defaults or `-EINVAL`, so client code must know which hardware features are optional; link-up checks are enforced in some wrappers (for example `ntb_mw_get_align()`); callback validity rules in `ntb_dev_ops_is_valid()` are subtle and effectively encode API invariants.
