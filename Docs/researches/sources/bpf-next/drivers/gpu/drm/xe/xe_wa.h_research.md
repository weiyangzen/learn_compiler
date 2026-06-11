# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_wa.h

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wa.h`
Purpose: public interface and query macros for workaround processing and active OOB checks.

Important symbols/configuration: init/process/dump prototypes, `XE_GT_WA()`, `XE_DEVICE_WA()`, and `XE_DEVICE_WA_DISABLE()` macros.

Dependencies: relies on generated OOB enum names and the active bitmaps populated by `xe_wa.c`.

Integration role: lets other Xe modules ask “is workaround X active on this GT/device?” without embedding platform logic locally.

Risks: the macros assert that OOB bookkeeping was initialized first; calling them too early is a logic bug. They are for generated OOB workarounds only, not the GT/engine/LRC RTP tables.

Study notes: this header explains how non-central workaround call sites are expected to gate behavior.
