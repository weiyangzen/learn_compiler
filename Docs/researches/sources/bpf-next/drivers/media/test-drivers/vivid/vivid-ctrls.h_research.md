# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-ctrls.h

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-ctrls.h`
Small public interface for the control subsystem: it exposes `enum vivid_hw_seek_modes` and the `vivid_create_controls()` / `vivid_free_controls()` lifecycle hooks. This header is the dependency bridge for radio seek capability reporting and for all device bring-up paths that need control handlers.
