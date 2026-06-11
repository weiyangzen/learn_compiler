# Research: sources/bpf-next/drivers/dax/hmem/hmem.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/hmem/hmem.c`
- Consumer side for HMEM soft-reserved memory. Converts platform-advertised HMEM resources into DAX regions/devices, while deferring or dropping ranges that should be claimed by CXL.
- Important symbols: `dax_hmem_probe()`, `__hmem_register_device()`, `hmem_register_cxl_device()`, deferred `process_defer_work()`, ordered workqueue `dax_hmem_wq`, and `region_idle` module param.
- Dependencies / integration: cooperates with `device.c`, DAX core, and the CXL subsystem. It requests `cxl_acpi` and `cxl_pci` modules so CXL can claim IORES_DESC_CXL ranges before HMEM falls back.
- Risks / study notes: the fallback/deferral policy is subtle and race-sensitive. `did_probe` prevents repeated CXL deferral scans. If CXL claims a resource, HMEM should stay away; otherwise it creates platform `hmem` devices over the leftover range.
