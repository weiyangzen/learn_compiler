# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/shmem_utils.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/shmem_utils.h`
- Purpose/integration: Public declarations for the shmem utility layer used elsewhere in GT code and selftests.
- Key symbols/deps/risks: Defines the API surface for shmem creation, pin-mapping, and read/write helpers against `struct file`, `struct drm_i915_gem_object`, and `struct iosys_map`. The header is intentionally narrow; ownership and lifetime rules remain in the C implementation.
