# Research: sources/bpf-next/arch/powerpc/platforms/pseries/setup.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/setup.c`
- Purpose: main pSeries machine setup file, defining the platform probe/setup/init paths, firmware feature discovery, PHB discovery, security mitigation setup, power-off behavior, exception-mode toggles, and machine descriptor.
- Key symbols/config: major flows include `pSeries_probe()`, `pSeries_setup_arch()`, `pseries_init()`, `fwnmi_init()`, `pSeries_cmo_feature_init()`, `pSeries_discover_phbs()`, and `pseries_setup_security_mitigations()`. It installs many `ppc_md` hooks, manages LPAR-specific behavior, configures radix/hash constraints, DTL buffers, RNG, SR-IOV resource fixups, CPU hotplug hooks, and relocation-on-exception state.
- Dependencies/integration/risk: this is the integration hub for most files in the directory and depends on RTAS, hcalls, OF, PCI, EEH, IOMMU, SMP, security features, kexec, and early memory allocators. Study notes: several platform behaviors are conditional on firmware features; CMO parsing uses `papr_sysparm_get()` on a mutable buffer; and many low-level transitions here are partition-wide or early-boot-only.
