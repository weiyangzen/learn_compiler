# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_v4l2.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_v4l2.c`
**Purpose:** primary PCI/V4L2 integration unit for AtomISP: hardware identification, firmware loading, PM, IRQ setup, media graph registration, sensor probing, and CSI lane programming. **Key symbols/config:** DFS tables/configs per SoC (`dfs_config_*`), `atomisp_pci_probe/remove`, `atomisp_power_on/off`, `atomisp_suspend/resume`, `atomisp_csi_lane_config`, `atomisp_register_entities`, module params `dbg_level`, `dbg_func`, `pad_w`, `pad_h`. **Deps/integration:** sits at the top of the stack, calling CSS, HMM, MSI IRQ, media/V4L2, async notifier, firmware, gmin platform, and IOSF/PCI register access; it orchestrates both “full ISP” and `pm_only` fallback modes. **Risks/study notes:** platform branching is dense and hardware-workaround heavy, so revision handling is critical; suspend explicitly aborts while streaming; several flows depend on exact cleanup ordering; sensor probing mixes legacy platform registration with modern media graph setup; CSI lane configuration only supports enumerated lane tuples, making mismatched firmware/platform data a hard failure.
