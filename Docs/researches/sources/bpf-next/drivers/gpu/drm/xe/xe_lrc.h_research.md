# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_lrc.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_lrc.h`
- Purpose: public API for LRC creation, ring manipulation, register access, timestamping, snapshots, and seqno fence wiring.
- Key symbols: `struct xe_lrc_snapshot`, creation flags like `XE_LRC_CREATE_RUNALONE` and `XE_LRC_CREATE_USER_CTX`, ring helpers, seqno/timestamp helpers, and `xe_lrc_setup_wa_bb_with_scratch()`.
- Dependencies/configuration: exposes `struct xe_lrc` from `xe_lrc_types.h` and ties into DRM printer, exec queue, VM, and fence APIs.
- Integration role: concentrates nearly all non-internal LRC operations used by submission and debug code.
- Risks/study notes: header exposes a broad surface area, so callers can mutate HW-context state directly through register/ring helpers.
