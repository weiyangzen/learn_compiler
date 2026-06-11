# Research: sources/bpf-next/drivers/cxl/cxl.h

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/cxl.h`
- Core internal CXL header: defines register layout constants, topology object types, decoder / region / port data structures, and the driver-internal API shared by CXL ACPI, PCI, port, region, PMEM, and DAX code.
- Important symbols: HDM decoder register macros, `cxl_hdm_decoder_count()`, interleave/granularity encode-decode helpers, object structs like `cxl_decoder`, `cxl_port`, `cxl_region`, `cxl_memdev`-adjacent bridge types, and `struct cxl_driver` with custom bus registration helpers.
- Integration role: this is the schema for the CXL object model. Other files consume it to build port hierarchies, map component/device registers, create endpoint/root decoders, manage PMEM/NVDIMM bridges, and expose device types via `CXL_DEVICE_*` ids and modaliases.
- Risks / study notes: many invariants are only documented in comments and flags; state transitions for decoders/regions are spread across fields and callbacks. Pay attention to `__counted_by`, `DEFINE_FREE`, config-gated inline stubs, and address-translation helpers because they affect ABI-visible sysfs/debug behavior and teardown safety.
