# Research: sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock.c`
- Purpose: constructs synthetic VC4/VC5 DRM device topologies for KUnit tests.
- Important symbols: mock descriptor structs/macros (`VC4_MOCK_*`), static topology descriptors `vc4_mock` and `vc5_mock`, builders `__build_one_pipe`, `__build_mock`, device factory `__mock_device`, public wrappers `vc4_mock_device`, `vc5_mock_device`.
- Dependencies/configuration: depends on `vc4_mock.h`, KUnit DRM helper allocators, internal VC4 CRTCs/output descriptors such as `bcm2835_pv0_data`, `bcm2711_pv*`, `bcm2835_txp_data`, and `vc4_kms_load`.
- Integration role: reusable test fixture that fabricates realistic encoder/connector/CRTC graphs without real hardware.
- Risks: topology descriptors hard-code expected pipe/output combinations; if production topology tables change, tests must be kept in sync.
- Study notes: devices are actually registered with DRM and unregistered through a KUnit action wrapper, giving tests a more complete atomic/KMS environment.
