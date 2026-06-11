# Research: sources/bpf-next/drivers/gpu/drm/sysfb/Kconfig

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/Kconfig`
Purpose: Kconfig menu for generic “system framebuffer” DRM drivers.

- Important symbols/config: helper symbol `DRM_SYSFB_HELPER`; frontend drivers `DRM_COREBOOTDRM`, `DRM_EFIDRM`, `DRM_OFDRM`, `DRM_SIMPLEDRM`, `DRM_VESADRM`; each selects `APERTURE_HELPERS`, `DRM_CLIENT_SELECTION`, GEM/KMS helpers, and usually `DRM_SYSFB_HELPER`.
- Dependencies: architecture/firmware gates such as `MMU`, `EFI`, `OF`, `X86`, `GOOGLE_FRAMEBUFFER_COREBOOT`, `SYSFB`.
- Integration role: controls which sysfb-backed platform DRM shims are built and which shared helpers become available.
- Risks/study notes: `EFIDRM` and `VESADRM` are mutually constrained against `SYSFB_SIMPLEFB` unless `COMPILE_TEST`; this matters when studying platform-driver takeover order.
