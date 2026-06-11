# Research: sources/bpf-next/arch/powerpc/platforms/pseries/pseries.h

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/pseries.h`
- Purpose: central pSeries platform header declaring DLPAR, PCI, RAS, security, RNG, PMEM, and machine-check entry points plus a few exported globals.
- Key symbols/config: exposes `rtas_poweron_auto`, `pseries_pci_controller_ops`, CMO parameters, `pseries_security_flavor`, and conditional stubs for memory hotplug / CPU hotplug / hash-MMU-only helpers.
- Dependencies/integration/risk: this header is the cross-file contract for most of the directory. Study focus should be which initcall-level features are optional by Kconfig and which APIs are expected by `setup.c` and the generic PPC machine descriptor.
