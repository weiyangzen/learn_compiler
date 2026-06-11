# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pcode.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pcode.c`
- Purpose: serializes mailbox communication with PCODE firmware and provides a narrow driver-facing API.
- Important symbols: `__pcode_mailbox_rw()`, `pcode_mailbox_status()`, `xe_pcode_write*_timeout()`, `xe_pcode_read()`, `xe_pcode_request()`, `xe_pcode_init_min_freq_table()`, `xe_pcode_ready()`, `xe_pcode_probe_early()`.
- Dependencies/integration: uses MMIO registers from `xe_pcode_api.h`, per-tile mutex, early probe, resume flow, and LLC-dependent frequency-table programming.
- Risks/study notes: mailbox access is lock-serialized and checks `skip_pcode`. `xe_pcode_request()` intentionally retries with preemption disabled after a short timeout to maximize request density. dGPU-only init-status polling can block for up to 3 minutes.
