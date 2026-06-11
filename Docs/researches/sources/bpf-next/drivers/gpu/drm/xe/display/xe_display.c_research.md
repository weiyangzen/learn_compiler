# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_display.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display.c`
Main display integration layer between xe core and shared Intel display code. It wires probe/defer hooks, early/full init and teardown, registration, IRQ dispatch, suspend/resume/runtime PM, D3cold handling, and parent-interface setup (`xe_display_bo_interface`, `xe_display_pcode_interface`, etc.); dependencies are extensive across DRM, intel display modules, xe display helpers, IRQ regs, and platform helpers. Integration role is orchestration rather than hardware programming; study notes: nearly every path is gated by `xe->info.probe_display`, cleanup ordering is carefully staged, and there are implicit root-device assumptions like `has_auxccs()` returning true only for `XE_ALDERLAKE_P`.
