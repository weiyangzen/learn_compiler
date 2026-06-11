# Research: sources/bpf-next/drivers/edac/amd64_edac.h

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/amd64_edac.h`
- Purpose: companion header for `amd64_edac.c`, defining register offsets, address-decoding helpers, controller-private structs, and the per-family ops interface.
- Important symbols: `struct amd64_pvt` holds raw register snapshots, topology, family flags, UMC data, and injection state; `struct low_ops` abstracts family-specific behavior. Helpers like `get_dram_base()`, `get_dram_limit()`, `dram_intlv_en()`, and `extract_syndrome()` encode the address-translation model used in the `.c` file.
- Dependencies/integration: pulls in EDAC, PCI, MSR, CPU ID, and AMD MCE helpers. Macros such as `amd64_read_pci_cfg()` wrap logged config-space accesses; inline cache disable/enable helpers support debug injection.
- Risks: this header is dense with silicon-specific register semantics and model-dependent helper behavior, especially for DCT interleave/hoist and UMC register versioning (`zn_regs_v2`). Small changes here can silently alter decoding across many code paths.
- Study notes: the long SysAddr/DramAddr/InputAddr comment is foundational; most of the large `.c` file is implementing that model for different AMD generations.
