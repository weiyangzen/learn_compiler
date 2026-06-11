# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/adreno_common.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/adreno_common.xml`
- Purpose: shared foundational XML for Adreno generations, defining common enums/bitsets and a common `AXXX` register domain used across older cores plus later shared concepts.
- Important symbols/configuration: top-level `chip` enum is the cross-file variant key; reusable enums include compare/stencil/blend/depth/render/swap/MSAA/thread/tessellation/address/line/prefetch/pipe identifiers; bitsets such as `adreno_rb_stencilrefmask`, `adreno_reg_xy`, and `adreno_cp_protect` provide inline packed-field types; the `AXXX` domain describes common CP/register-ring state, interrupts, scratch regs, queue thresholds, and event writeback registers.
- Dependencies: only imports the copyright XML, making this the base dependency for many other files.
- Integration role: this is the shared schema vocabulary layer. Later generation-specific XML import it for common field types (`adreno_compare_func`, `a3xx_msaa_samples`, `a3xx_color_swap`, `chip`) and for cross-generation register descriptions.
- Risks: comments document uncertainty in several areas (`RB_COPY_DEPTH_STENCIL`, `a6xx_tex_prefetch_cmd`, shader instruction buffer behavior), so some symbols are reverse-engineered rather than vendor-specified. The `AXXX` domain is explicitly “common between a2xx and a3xx”, so consumers should not project its scope onto newer blocks without checking imports/usage.
- Study notes: start here when deciphering type references in the generation-specific XML. The `chip` enum plus `variants`/`varset="chip"` in downstream files are the backbone of how one schema describes multiple Adreno families.
