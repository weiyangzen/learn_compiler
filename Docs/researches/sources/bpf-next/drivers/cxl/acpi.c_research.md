# Research: sources/bpf-next/drivers/cxl/acpi.c

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/acpi.c`
This is the ACPI platform-discovery driver for CXL: it parses CEDT structures (`CFMWS`, `CXIMS`, `CHBS`), evaluates QTG `_DSM`, creates root decoders and host-bridge ports/dports, reflects CXL windows into `iomem_resource`, and optionally adds PMEM bridges. Critical symbols are `cxl_do_xormap_calc()` / `cxl_apply_xor_maps()` for XOR interleave translation, `__cxl_parse_cfmws()`, `add_cxl_resources()`, and `cxl_acpi_probe()`; dependencies span ACPI, PCI roots, HMAT/PRM helpers, and CXL core types. The code is deliberately defensive but intricate: resource publication mutates a private resource tree while pairing public iomem resources back to decoders, mixed CHBS hierarchy versions are only partially tolerated, and most parser failures are logged but intentionally not fatal for the entire driver.
