# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.h`
- Purpose: public API for PHY control and FEC state transitions.
- Important exports: enable/disable PHY, program lane settings/drive settings, set FEC ready/enable, and write sink RX power control.
- Dependencies: `link_service.h`.
- Integration role: consumed by capability verification, training, and commit-time link programming.
- Risks/study notes: header itself is straightforward; semantics around state mutation live entirely in the `.c`.
