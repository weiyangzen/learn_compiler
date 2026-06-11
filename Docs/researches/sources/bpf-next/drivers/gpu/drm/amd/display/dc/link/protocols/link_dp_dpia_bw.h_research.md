# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.h`
- Purpose: public interface for USB4 bandwidth allocation and validation.
- Important exports: enable mode, allocate per-stream BW, handle link-level plug/unplug allocation, compute DP overhead, handle status IRQs, and validate aggregated tunnel bandwidth.
- Important types: `usb4_router_validation_set` captures the per-router aggregation model used by validation.
- Dependencies: `link_service.h`.
- Integration role: shared contract between IRQ handling, stream validation, and DPIA setup.
- Risks/study notes: comments describe expected behavior clearly; actual persistence and synchronization live in `dc_link` state, not in this interface.
