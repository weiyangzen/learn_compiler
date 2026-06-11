# Research: sources/bpf-next/arch/arm/mach-mv78xx0/mpp.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mv78xx0/mpp.h`
- Very large pinmux macro catalog for MV78xx0 MPP pins. It encodes selection value, direction capability, and availability on MV78100 A0 for each pin alternative.
- Integration role: board files like Buffalo WXL compose `wxl_mpp_config[]` from these constants. Risk: all configuration is compile-time, with no runtime validation beyond the lower-level Orion helper.
