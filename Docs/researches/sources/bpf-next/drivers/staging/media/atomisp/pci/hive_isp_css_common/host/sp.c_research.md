# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp.c`
Minimal host SP helper that conditionally enables/disables SP IRQ signaling. It mirrors the ISP pattern and relies on the SP control-bit helpers; there is no extra policy beyond the “enable then clear” sequence.
