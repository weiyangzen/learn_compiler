# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_binary_headers.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_gsc_binary_headers.h`
- Purpose/integration: Packed header definitions for parsing GSC firmware binaries: pointer layout, BPDT, CPD, and manifest records.
- Key symbols/deps/risks: `intel_gsc_layout_pointers`, `intel_gsc_bpdt_header/entry`, `intel_gsc_cpd_header_v2/entry`, and `intel_gsc_manifest_header` provide the offsets and masks consumed by GSC firmware parsing. This is binary-ABI material; alignment, masks, and signatures are the important study points.
