# Research: sources/bpf-next/include/linux/pds/pds_auxbus.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pds/pds_auxbus.h`
- Defines the auxiliary-bus wrapper used for PDS client devices.
- `struct pds_auxiliary_dev` embeds `struct auxiliary_device`, stores the backing VF `pci_dev`, and carries a `client_id` assigned through the PDS client-registration path.
- `pds_client_adminq_cmd()` is the key integration hook: auxiliary drivers can submit client-scoped AdminQ requests and receive typed completions.
- Dependencies are `linux/auxiliary_bus.h` plus the AdminQ unions/types from the PDS headers included elsewhere.
- Risks and study notes: `req_len` and `flags` semantics are not documented here, so callers must match the implementation exactly. This header is thin; the real behavior is in how PF/VF routing and client IDs are managed by the core driver.
