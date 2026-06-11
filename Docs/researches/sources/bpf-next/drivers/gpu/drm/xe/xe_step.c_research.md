# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_step.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_step.c`
- Purpose: Maps PCI/GMD revision identifiers to normalized platform/graphics/media/basedie stepping enums.
- Important symbols/config: Static revid tables per platform/subplatform, `xe_step_platform_get()`, `xe_step_pre_gmdid_get()`, `xe_step_gmdid_get()`, and `xe_step_name()`. Unknown revids warn and then either borrow the next known stepping or fall back to `STEP_FUTURE`.
- Dependencies/integration/risk/study: Depends on device/platform descriptors and is used by workaround/feature-gating logic elsewhere. Risk is table drift: hard-coded platform mappings must be kept aligned with new steppings, and the “use next known entry” fallback is intentionally conservative but imprecise.
