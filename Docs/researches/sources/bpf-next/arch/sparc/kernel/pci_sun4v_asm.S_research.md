# Research: sources/bpf-next/arch/sparc/kernel/pci_sun4v_asm.S

Source group: `group-000890-4b9d8396e711`
Grouped report: `Docs/researches/groups/group-000890-4b9d8396e711_research.md`

## `sources/bpf-next/arch/sparc/kernel/pci_sun4v_asm.S`
- Purpose: SPARC assembly wrappers around sun4v PCI fast-trap hypervisor calls.
- Important symbols: one `ENTRY/ENDPROC` per HV function, including `pci_sun4v_iommu_map`, `pci_sun4v_config_get/put`, MSIQ/MSI/message operations, and IOTSB config/bind/map/demap.
- Dependencies/config: uses `HV_FAST_*` trap IDs from `asm/hypervisor.h`; arguments and return-value shuffling follow SPARC calling convention and sometimes store output registers into caller-provided pointers.
- Integration role: low-level ABI boundary between C code and hypervisor services; all higher-level sun4v PCI DMA/config/MSI logic depends on these wrappers.
- Risks: several wrappers normalize errors differently (`iommu_map` returns negative status or mapped count, `config_get` returns all ones on error, others return raw status); misuse of argument order would be hard to debug.
- Study notes: many wrappers preserve `%o5` or use `%g1` as a temporary because `%o5` carries the fast-trap selector.
