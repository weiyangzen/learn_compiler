# Research: sources/bpf-next/tools/testing/cxl/test/cxl.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/test/cxl.c`
- Purpose: main CXL topology emulator and replay harness for CXL test scenarios.
- Important symbols: large fake topology arrays (`cxl_host_bridge`, `cxl_root_port`, `cxl_switch_*`, `cxl_mem`, `cxl_rcd`), packed `mock_cedt`, decoder registry (`DEFINE_XARRAY(decoder_registry)`), `cxl_mock_ops`, `cxl_test_init()/exit()`.
- Dependencies: platform devices, ACPI/CEDT types, CXL core APIs, genpool resource allocation, mock callback interface, watermark exports from linked test modules.
- Integration role: creates synthetic ACPI/CXL topology, intercepts discovery/decoder setup, persists decoder programming across re-enumeration, and exposes sysfs knobs like `decoder_reset_preserve_registry`.
- Risks: very high complexity and tight coupling to CXL core internals; registry keys encode `port->uport_dev` pointer plus decoder id, so replay assumptions are topology- and lifetime-sensitive; many paths rely on exact enumeration order.
- Study notes: the most important design is “use real CXL code with mocked enumeration/resources.” The decoder registry is central for region replay tests and differentiates enabled vs disabled decoder restoration.
