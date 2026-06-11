# Research: sources/bpf-next/drivers/gpu/drm/vc4/Kconfig

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/Kconfig`
- Purpose: Kconfig entries for the VC4 DRM driver, optional HDMI CEC support, and KUnit tests.
- Important symbols/configuration: `config DRM_VC4`, `DRM_VC4_HDMI_CEC`, `DRM_VC4_KUNIT_TEST`; dependency set includes BCM/Raspberry Pi firmware, DRM, audio, clocks, PM; selects many DRM display helpers and `DRM_EXEC`.
- Dependencies/configuration: KUnit tests require both `DRM_VC4` and `KUNIT`; CEC helper support is optional.
- Integration role: controls core driver build and test coverage for the VC4 stack.
- Risks: firmware dependency note is explicit: display setup can be clobbered unless `avoid_warnings=2` is present.
- Study notes: KUnit tests are framed as developer-only and default on under `KUNIT_ALL_TESTS`.
