# Research: sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock.h`
- Purpose: shared declarations for VC4 KUnit mock objects and helper utilities.
- Important symbols: `vc4_find_crtc_for_encoder`, `struct vc4_dummy_crtc`, `struct vc4_dummy_output`, `encoder_to_vc4_dummy_output`, prototypes for dummy plane/output/CRTC builders and atomic add/del helpers.
- Dependencies/configuration: includes `../vc4_drv.h` and KUnit macros in inline helper.
- Integration role: interface layer between test cases and mock fixture implementation files.
- Risks: inline `vc4_find_crtc_for_encoder` asserts that an encoder maps to exactly one CRTC in mock setups.
- Study notes: helpers return plain DRM objects or thin wrappers around VC4-specific structs.
