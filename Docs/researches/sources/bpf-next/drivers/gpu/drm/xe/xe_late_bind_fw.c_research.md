# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw.c`
- Purpose: loads “late bind” firmware blobs via an MEI component after the Xe device is up, currently with explicit fan-control firmware support.
- Key symbols: `parse_lb_layout()` and `parse_cpd_header()` validate nested firmware container formats and extract manifest version; `__xe_late_bind_fw_init()` selects/request firmware blobs; `xe_late_bind_work()` pushes payloads through `intel_lb_component_ops`; `xe_late_bind_init()` wires the MEI component and ordered workqueue.
- Dependencies/configuration: depends on component framework, firmware loader, Intel late-bind MEI interfaces, pcode fan-count query, PM runtime, and `CONFIG_INTEL_MEI_LB` plus `CONFIG_INTEL_MEI_GSC`.
- Integration role: `xe_late_bind` acts as a deferred firmware side channel outside the normal GuC/GSC firmware path; initialization can queue work before the MEI component binds, then retries payload submission on `-EBUSY`.
- Risks/study notes: firmware layout parsing is strict and hard-fails on malformed headers; worker waits up to 20s for component binding, then permanently drops the payload on failure; payloads are copied into drmm-managed memory and nulled to prevent reattempts after fatal errors.
