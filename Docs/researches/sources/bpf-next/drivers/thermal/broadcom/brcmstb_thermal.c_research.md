# Research: sources/bpf-next/drivers/thermal/broadcom/brcmstb_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/broadcom/brcmstb_thermal.c`
- Purpose: Broadcom STB AVS TMON driver with temperature reads plus optional low/high threshold interrupt handling on supported variants.
- Important symbols: AVS TMON registers, trip metadata table `avs_tmon_trips[]`, conversion helpers `avs_tmon_code_to_temp()/temp_to_code()`, `brcmstb_get_temp()`, `brcmstb_set_trips()`, IRQ thread `brcmstb_tmon_irq_thread()`, process-node parameter tables for 8nm/16nm/28nm.
- Dependencies/integration: OF thermal-zone sensor; some compatibles expose only `.get_temp`, while the 28nm path wires `.set_trips` for low/high temperature interrupt use.
- Risks/study notes: interrupt handling disables whichever edge fired until thermal core reprograms trips; the interrupt path reports the latched interrupt temperature rather than a fresh sample, which is intentional; conversion clamps to non-negative temperatures in `brcmstb_get_temp()`.
