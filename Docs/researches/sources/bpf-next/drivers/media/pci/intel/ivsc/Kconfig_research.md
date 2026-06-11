# Research: sources/bpf-next/drivers/media/pci/intel/ivsc/Kconfig

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ivsc/Kconfig`
- Purpose: build-time configuration entry for Intel Visual Sensing Controller support.
- Key symbols/config: `CONFIG_INTEL_VSC` depends on `INTEL_MEI`, `ACPI`, and `VIDEO_DEV`, selects media-controller and fwnode/subdev APIs, and documents the split into ACE and CSI MEI-driven modules.
- Dependencies/integration/risks: build enablement is all-or-nothing for both `ivsc-ace` and `ivsc-csi`; `depends on IPU_BRIDGE || !IPU_BRIDGE` effectively tolerates builds with or without the bridge enabled, which matters because the runtime code still calls `ipu_bridge_init()`.
