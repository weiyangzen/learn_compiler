# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-hawi.c

Source group: `group-003025-5bb0be1cb435`
Grouped report: `Docs/researches/groups/group-003025-5bb0be1cb435_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-hawi.c`
- Purpose: Qualcomm Hawi TLMM driver with GPIOs, egpio-capable pads, `UFS_RESET`, dedicated `SDC2_*` pads, and a PDC wake IRQ map.
- Important symbols/configuration: `PINGROUP()` has 12 mux slots including egpio; `SDC_QDSD_PINGROUP()` and `UFS_RESET()` model special pads; `hawi_pdc_map[]` carries wake-routing data; `hawi_tlmm.egpio_func = 11`; `ngpios = 227` means GPIO-capable space includes `UFS_RESET` but excludes the three SDC2 pads.
- Dependencies: Linux module/OF/platform scaffolding and `pinctrl-msm.h`.
- Integration role: Binds to `qcom,hawi-tlmm` and delegates all operational behavior to the common MSM TLMM core via `msm_pinctrl_probe()`.
- Risks: Like Eliza, the file uses dummy groups to preserve index alignment, so not every numbered slot is a normal requestable GPIO. The muxing is especially dense around QUP, display sync, nav/GNSS, UIM, QSPI/SDC4, and egpio ranges; small data-entry mistakes can silently remap board-critical pins. Wake behavior depends on the large static `hawi_pdc_map[]`.
- Study notes: Hawi mixes consumer I/O (`i2s*`, `uim*`, `usb*`) with modem/nav/debug functions on the same pads. Track conflicts from `*_groups[]` into the indexed `hawi_groups[]` table; that table is the best single view of each pin’s alternate-function priority.
