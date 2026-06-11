# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.h`
- Purpose: public API for training orchestration plus many shared helpers used by encoding-specific submodules.
- Important exports: full training entry points, DPCD write/read helpers, LTTPR configuration, training-setting construction, lane-status predicates, logging, AUX interval translation, and utility conversions.
- Dependencies: `link_service.h`.
- Integration role: this header is the common contract binding generic training logic, encoding-specific trainers, and higher-level commit/detection code.
- Risks/study notes: interface is broad and exposes many low-level helpers, which increases cross-file coupling.
