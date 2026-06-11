# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_wa.c

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_wa.c`
Purpose: defines, processes, stores, and dumps Xe hardware workaround tables across device, GT, engine, LRC, and out-of-band categories using the RTP rule/action framework.

Important symbols/configuration: workaround tables `gt_was[]`, `engine_was[]`, `lrc_was[]`, generated OOB/device-OOB tables, processors `xe_wa_process_device_oob()`, `xe_wa_process_gt_oob()`, `xe_wa_process_gt()`, `xe_wa_process_engine()`, `xe_wa_process_lrc()`, allocators `xe_wa_device_init()/xe_wa_gt_init()`, dump helpers, and `xe_wa_apply_tile_workarounds()` for a small class of tile-level non-RTP workarounds.

Dependencies: `xe_rtp` rule engine, platform/step matching, register definitions, MMIO helpers, generated workaround lists, SR-IOV checks, and drm-managed allocations.

Integration role: this is the workaround catalog and activation engine. Other Xe code checks the active bitmaps or consumes the precomputed save/restore register lists to program hardware at the right lifecycle stage.

Risks: correctness depends on exact platform/version/step matching and on choosing the right workaround class (GT vs engine vs LRC vs OOB). Some entries intentionally skip readback verification or apply to “first render/compute” only; those constraints matter for resets and multi-engine setups. Generated OOB tables are build-time dependencies, so table drift can change runtime behavior without local source edits here.

Study notes: the top doc block is valuable. Read it with `xe_wa.h`; then inspect one path each for GT, engine, and LRC processing to understand how RTP tables become active bitmaps or save/restore lists.
