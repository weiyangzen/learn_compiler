# Research: sources/bpf-next/drivers/gpu/drm/tidss/Kconfig

Source group: `group-001813-be19e32ecaef`
Grouped report: `Docs/researches/groups/group-001813-be19e32ecaef_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/Kconfig`
- Purpose: Kconfig entry for the TI Display SubSystem DRM driver.
- Important configuration: `config DRM_TIDSS` is tristate; depends on `DRM && OF` and architecture `ARM || ARM64 || COMPILE_TEST`; selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_DISPLAY_HELPER`, `DRM_BRIDGE_CONNECTOR`, and `DRM_GEM_DMA_HELPER`.
- Integration role: gates build inclusion of the TI Keystone/AM65x/J721E display driver stack and pulls in the helper subsystems it assumes at compile time.
- Risks: no finer-grained SoC feature switches are visible here, so feature differentiation appears deferred to runtime/other source files.
- Study note: `COMPILE_TEST` support is useful for non-ARM build coverage even though runtime deployment is TI SoC-specific.
