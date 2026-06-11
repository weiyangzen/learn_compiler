# Research: sources/bpf-next/tools/testing/nvdimm/test/ndtest.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/test/ndtest.c`
- Purpose: synthetic non-ACPI NVDIMM bus/platform test driver that instantiates DIMMs, regions, labels, resources, and sysfs knobs for libnvdimm testing.
- Important symbols: static topology data (`dimm_group1`, `dimm_group2`, `bus0_regions`, `bus1_regions`, `bus_configs`), command handler `ndtest_ctl()`, resource allocator `ndtest_alloc_resource()`, region creation `ndtest_create_region()`, bus/device init/teardown in `ndtest_init()` / `ndtest_probe()`.
- Dependencies: `watermark.h`, `nfit_test.h`, `ndtest.h`, libnvdimm APIs, `gen_pool`, `vmalloc`, platform driver model, `nfit_test_setup()` for I/O wrapper registration.
- Integration role: provides a fake NVDIMM environment without NFIT tables, exercising bus registration, DIMM attributes, label/config commands, and PMEM / IO namespace region construction.
- Risks: hardcoded topology sizes (`NUM_DCR = 4`, `NDTEST_MAX_MAPPING = 6`) and DMA/resource pool assumptions must match the synthetic config; resource lifetime is devm-driven but also tracked globally in `instances[]`.
- Study notes: the `fail_cmd` / `fail_cmd_code` sysfs knobs are deliberate failure-injection points for command-path tests.
