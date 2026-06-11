# Research: sources/bpf-next/drivers/platform/x86/intel/atomisp2/pm.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/pm.c`
- Purpose: PCI dummy driver whose only job is to power-gate the Intel ISP into D3/D3cold for power savings and S0ix entry.
- Important symbols: `isp_set_power()` uses IOSF MBI PMC register `ISPSSPM0`; suspend path disables CSI ports, saves PCI state, then power-gates.
- Dependencies/integration: PCI, runtime PM, `iosf_mbi`, device PM ops; binds Intel PCI IDs `0x0f38` and `0x22b8`.
- Risks/study notes: relies on polling hardware state within 50 ms; comments note config-space access is lost after power-gating, so ordering is critical.
