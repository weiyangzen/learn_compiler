# Research: sources/bpf-next/drivers/misc/ocxl/pci.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/pci.c`
- Purpose: generic OCXL PCI probe/remove driver.
- Important symbols: `ocxl_pci_tbl`, `ocxl_probe()`, `ocxl_remove()`, exported `ocxl_pci_driver`.
- Dependencies: `ocxl_function_open/close`, `ocxl_function_afu_list`, file registration helpers.
- Integration role: opens a PCI function, enumerates its AFUs, and exposes each through the file layer; teardown unregisters AFUs then closes the function.
- Risks: probe logs AFU registration failures but still returns success, so partial availability is allowed. Cleanup is delegated into `ocxl_file_register_afu()`, which is not visible here.
- Study notes: use this with `main.c` to trace driver load path; per-AFU registration is intentionally best-effort.
