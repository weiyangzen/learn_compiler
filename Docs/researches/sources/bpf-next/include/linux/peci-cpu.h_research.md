# Research: sources/bpf-next/include/linux/peci-cpu.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/peci-cpu.h`
- CPU-oriented PECI helper header for Intel platforms.
- Important symbols are the VFM packing/extraction macros, `X86_VENDOR_INTEL`, the `PECI_PCS_*` command/index constants, and the higher-level read helper prototypes such as `peci_temp_read()`, `peci_pcs_read()`, `peci_pci_local_read()`, and `peci_mmio_read()`.
- Dependencies include generic kernel types and the x86 Intel family header pulled in from the arch tree.
- Integration role: higher-level PECI drivers use this to match Intel CPUs and issue standardized temperature, package-config, PCI, and MMIO reads through the generic PECI bus/device layer.
- Risks and study notes: the VFM macros are copied from x86 headers, so they must remain in sync with the canonical definitions. This header is Intel-specific even though PECI core is generic, so portability assumptions should stop here.
