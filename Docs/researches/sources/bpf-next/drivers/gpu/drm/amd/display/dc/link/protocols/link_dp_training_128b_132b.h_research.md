# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.h`
- Purpose: public interface for the DP 2.x 128b/132b training submodule.
- Important exports: run training, derive training settings, and choose LTTPR mode.
- Dependencies: includes `link_dp_training.h`, so it layers atop the generic training contract.
- Integration role: used by generic training code as the encoding-specific backend.
- Risks/study notes: intentionally small surface; most complexity remains in the implementation and shared training structures.
