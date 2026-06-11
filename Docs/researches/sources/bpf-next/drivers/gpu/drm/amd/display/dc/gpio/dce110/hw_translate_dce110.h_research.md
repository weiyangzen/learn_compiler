# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.h`
Declaration-only shim for the DCE11 translator init entry point. It forward-declares `struct hw_translate` and lets version dispatch wire this implementation into the generic GPIO service; all behavior lives in the `.c`, so this header adds no guards beyond basic type exposure.
