# Research: sources/bpf-next/tools/testing/cxl/test/hmem_test.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/test/hmem_test.c`
- Purpose: optional minimal `hmem_platform` device injector for dax_hmem-related test paths.
- Important symbols: module param `hmem_test`, static `hmem_test_device`, `hmem_test_init()/exit()`, custom release that zeroes the object.
- Dependencies: `drivers/dax/bus.h`, platform device registration.
- Integration role: enables mock hmem resource walking paths when the feature is requested.
- Risks: extremely small scaffold; no functional workqueue action, so it exists mainly as a device-presence trigger.
- Study notes: `mock.c` special-cases device name `hmem_platform.1`, so the fixed `.id = 1` here matters.
