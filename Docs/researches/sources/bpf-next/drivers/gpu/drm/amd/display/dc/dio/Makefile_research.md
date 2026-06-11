# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/Makefile

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/Makefile`
- Purpose: Top-level build manifest for DIO/link/stream encoder implementations across virtual, DCN10, DCN20, DCN30+, gated by `CONFIG_DRM_AMD_DC_FP`.
- Important symbols/configuration: Defines per-generation object lists like `DIO_DCN10`, `DIO_DCN20`, `DIO_DCN30`, `DIO_DCN301`, `DIO_DCN31`, `DIO_DCN314`, `DIO_DCN32`, `DIO_DCN35`, `DIO_DCN321`, `DIO_DCN401`, `DIO_DCN42`; each is path-prefixed and appended to `AMD_DISPLAY_FILES`.
- Dependencies/integration: Shows which encoder implementations participate in the build and where generation splits happen.
- Risks/study notes: Build gating means some codepaths only exist when DC fast-path support is enabled. This file is the entry point for tracing which generation-specific encoder files matter.
