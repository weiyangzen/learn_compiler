# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_control.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_control.h`
Top-level CSS lifecycle/control API: `ia_css_init/uninit`, optional separate ISYS event queue enablement, SP/ISP status polling, and SP start/stop. It depends on the environment, firmware, and IRQ headers. Main study notes are the explicit init order (`ia_css_load_firmware()` first) and the deprecated transitional ISYS queue toggle.
