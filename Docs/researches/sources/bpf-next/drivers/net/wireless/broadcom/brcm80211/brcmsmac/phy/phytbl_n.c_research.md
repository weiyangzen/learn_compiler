# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.c

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.c`
- Purpose: large static table repository for N/MIMO PHY revisions 0, 3, 7, and 16.
- Important symbols/configuration: rev0 exports `mimophytbl_info_rev0` and `mimophytbl_info_rev0_volatile` built from tables like `frame_struct_rev0`, `frame_lut_rev0`, `tmap_tbl_rev0`, `tdtrn_tbl_rev0`, `pilot_tbl_rev0`, TDI tables per antenna and bandwidth, `noise_var_tbl*`, `mcs_tbl_rev0`, and per-core LUTs for gain/power/IQ/LOFT. Rev3 adds revision-specific `ant_swctrl_tbl_rev3*`, `frame_struct_rev3`, `noise_var_tbl_rev3`, rev3 LUTs, and separate volatile descriptor sets. Rev7 reuses much of rev3 but swaps in `tmap_tbl_rev7`, `noise_var_tbl_rev7`, and adds PAPD tables (`papd_comp_rfpwr_tbl_*`, `papd_comp_epsilon_tbl_*`, `papd_cal_scalars_tbl_*`). Rev16 exposes a reduced subset centered on noise/power/gain/IQ/LOFT LUTs.
- Dependencies: includes `<linux/kernel.h>`, `<types.h>`, and [`phytbl_n.h`](sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_n.h); uses `ARRAY_SIZE` and `struct phytbl_info`.
- Integration role: like the LCN table file, this is table payload plus metadata for a loader. The table IDs and offsets line up with the N-PHY constants from `phyreg_n.h`, enabling revision-specific PHY programming during initialization/calibration.
- Risks: the file is almost entirely magic-number data, so correctness depends on exact preservation of values, widths, offsets, and revision routing. There is visible data duplication across revisions, which raises maintenance drift risk. No validation or test scaffolding is visible here.
- Study notes: focus on the exported descriptor arrays first (`mimophytbl_info_rev0/rev3/rev7/rev16` and volatile variants). The static arrays underneath are best understood by category: framing/mapping, channel estimation/training, per-core gain and power LUTs, then PAPD support for later revisions.
