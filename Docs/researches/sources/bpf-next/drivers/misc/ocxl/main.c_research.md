# Research: sources/bpf-next/drivers/misc/ocxl/main.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/main.c`
- Purpose: minimal module init/exit for the OCXL stack.
- Important symbols: `init_ocxl()`, `exit_ocxl()`, `module_init/module_exit`.
- Dependencies: global powerpc capability `tlbie_capable`, OCXL file layer init/exit, and `ocxl_pci_driver`.
- Integration role: gates module load on required TLB invalidation capability, then brings up user-file support before registering the PCI driver.
- Risks: none complex here; startup ordering matters because PCI probe depends on file/device infrastructure already existing.
- Study notes: good entry point for boot sequence; real behavior lives in `pci.c`, file/context code, and link management.
