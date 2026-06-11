# Research: sources/bpf-next/include/crypto/scatterwalk.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/scatterwalk.h`
Core SG walking/mapping helper header used across crypto code. It provides start/skip/next/done helpers, HIGHMEM-aware mapping logic, D-cache flushing for destinations, SG slicing/chaining, and memcpy helpers for SG lists. Risks are subtle and performance-critical: page-boundary clamping differs with HIGHMEM, callers must use `done_src/dst` correctly, and SG chaining can hide multi-entry originals behind two descriptors.
