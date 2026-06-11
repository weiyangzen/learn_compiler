# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_g2g_test.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_guc_g2g_test.c`
- Purpose: live test harness for GuC-to-GuC (G2G) communication across GTs/tiles, including alternate CTB allocation schemes.
- Important symbols: `xe_guc_g2g_test_notification()`, `g2g_test_send()`, `g2g_slot_flat()`, `g2g_register_flat()`, `g2g_reinit()`, `g2g_run_test()`.
- Dependencies: live GT/GuC CT layer, G2G registration/actions, managed BO allocation, PM runtime, test-only firmware interface.
- Integration role: validates routing, seqno ordering, notification handling, and buffer-placement flexibility for multi-GT systems.
- Risks: high integration complexity; test mutates G2G CTB setup and must restore it. Skips production firmware builds because the test action is unavailable there.
- Study notes: there are really two tests: “default current driver scheme” and “recreate CTBs in host/tile memory and prove messaging still works.”
