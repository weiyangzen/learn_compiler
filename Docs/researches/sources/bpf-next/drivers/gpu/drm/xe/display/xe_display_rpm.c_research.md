# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_rpm.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_rpm.c`
Implements the display runtime-PM interface on top of xe PM helpers. Important behavior is returning the sentinel `INTEL_WAKEREF_DEF` (`ERR_PTR(-ENOENT)`) whenever a wakeref is conceptually held, mapping get/put calls to xe PM runtime APIs, and exposing `suspended()` via `pm_runtime_suspended`; it depends on intel display RPM types and xe PM/device headers. Integration role is compatibility glue for shared display power sequencing; risks are the three `assert_*` hooks being FIXME no-ops and the unusual sentinel convention that callers must tolerate.
