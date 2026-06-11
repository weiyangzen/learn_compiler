# Research: sources/bpf-next/drivers/misc/mei/Kconfig

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/Kconfig`
- Purpose: top-level configuration matrix for Intel MEI core, transport variants, embedded GSC/CSC devices, VSC transport, late-binding support, and subfeatures.
- Important symbols/config: `INTEL_MEI` base tristate plus child configs `INTEL_MEI_ME`, `..._TXE`, `..._GSC`, `..._CSC`, `..._VSC_HW`, `..._VSC`, `..._LB`; subordinate `source` includes for `hdcp`, `pxp`, `gsc_proxy`.
- Dependencies: primarily PCI/X86, with auxiliary ties to graphics (`DRM_I915`, `DRM_XE`), ACPI/SPI/GPIOLIB for VSC.
- Integration role: defines which object groups in `drivers/misc/mei/Makefile` are built and how MEI integrates with graphics/embedded controllers.
- Risks: multiple `depends on DRM_*!=n || COMPILE_TEST` conditions mean some features are build-testable without runtime providers; enabling only subsets can produce bus infrastructure without specific transport drivers.
- Study notes: `INTEL_MEI` itself creates `/dev/mei`; client-bus subdrivers like GSC proxy are separate toggles under this umbrella.
