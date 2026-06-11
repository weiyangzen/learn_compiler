# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_audio.h

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_audio.h`
- Purpose: private audio interface definition shared across Radeon display/audio source files.
- Important symbols/config: endpoint access macros `RREG32_ENDPOINT`/`WREG32_ENDPOINT`, backend vtables `struct radeon_audio_basic_funcs` and `struct radeon_audio_funcs`, public lifecycle/control declarations (`radeon_audio_init`, `detect`, `mode_set`, `dpms`, component-facing register helpers), and DCE3.2-specific helper prototypes.
- Dependencies/integration: ties generic audio orchestration to generation-specific implementations supplied in other source files; function-pointer layout mirrors the call pattern in `radeon_audio.c`.
- Risks/study notes: the contract is capability-by-NULL-function-pointer; missing hooks are expected on some generations, so callers must remain defensive as they do in `radeon_audio.c`.
