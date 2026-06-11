# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37e.h

Source group: `group-001731-899e9ac36c0b`
Grouped report: `Docs/researches/groups/group-001731-899e9ac36c0b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37e.h`
- Purpose: very feature-rich window/composition class with semaphores/notifiers, storage/format description, planar input, input LUT, CSC, color keying, blend-factor selection, present control, and interlock flags.
- Important symbols: `NVC37E_SET_SIZE/STORAGE/PARAMS` define source surface dimensions, layout, a large RGB/YUV format set, color space, range, CSC/degamma/clamp/swap behavior; `SET_PLANAR_STORAGE`, `SET_OFFSET`, `SET_POINT_IN`, `SET_SIZE_IN`, and `SET_SIZE_OUT` configure multi-plane input geometry; `SET_CONTROL_INPUT_LUT`, `SET_CSC_*`, and the `SET_COMPOSITION_*` family expose the color pipeline and programmable blend factors; `SET_PRESENT_CONTROL` and interlock/window-interlock flags manage scheduling.
- Dependencies/configuration: requires correct DMA handles for semaphore/notifier/input LUT/ISO planes, correct plane count matching the selected format, and accurate understanding of the many enum-coded composition factors.
- Integration role: this is a high-level per-window display/compositor class that likely feeds into the core display engine described by `c37d`.
- Risks/study notes: the largest correctness risk is selecting inconsistent plane storage, format, color space, and composition settings. The composition-factor matrix is especially easy to misuse because match/no-match and src/dst color/alpha selectors are all independent. A good study path is: format/layout first, then geometry/planes, then color pipeline, then composition/present/interlock.
