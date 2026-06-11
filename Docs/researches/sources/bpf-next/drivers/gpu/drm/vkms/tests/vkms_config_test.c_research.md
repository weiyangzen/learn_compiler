# Research: sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_config_test.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_config_test.c`
- Purpose: exhaustive KUnit validation of the in-memory VKMS configuration model.
- Important symbols: exercises constructors/destructors, `vkms_config_default_create()`, validity rules, attach/detach semantics for plane/CRTC/encoder/connector relationships, and connector status setters/getters.
- Dependencies: `vkms_config.h` iteration macros and exported config helpers.
- Integration role: documents the expected graph invariants enforced by `vkms_config_is_valid()`: bounded counts, one primary per CRTC, at most one cursor per CRTC, non-empty possible-CRTC/encoder sets, and cross-config attach rejection.
- Risks: the tests intentionally mutate configs into invalid states, so they reveal API contracts but not concurrency behavior.
- Study notes: this file is the best compact spec for the config subsystem’s rules and edge cases.
