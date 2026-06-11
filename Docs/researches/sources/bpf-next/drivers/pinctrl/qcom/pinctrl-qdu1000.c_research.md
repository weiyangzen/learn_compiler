# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qdu1000.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qdu1000.c`
- Purpose: Static DT-based TLMM description for QDU1000. Like other Qualcomm pinctrl files, it mostly declares pin/function/group/register metadata and registers a simple platform driver for `qcom,qdu1000-tlmm`.
- Important symbols/configuration:
  - `REG_BASE = 0x100000` and `REG_SIZE = 0x1000` shift per-GPIO control blocks into a nonzero MMIO region.
  - `qdu1000_pins` exposes GPIOs `0..150` plus `SDC1_*` dedicated pins; `ngpios = 151` matches GPIO count excluding the SD controller pins.
  - `enum qdu1000_functions` covers QUP, qlink, qspi, DDR PXI/BIST, Ethernet interrupt lines, timing signals, USB, and audio-related muxes.
  - `qdu1000_groups[]` contains many intentionally empty/dummy GPIO slots to preserve pin index alignment.
  - `QUP_I3C` and `UFS_RESET` macros are present, but only the SDC macro is used in the visible snippet.
- Dependencies: `pinctrl-msm.h` shared macros/core and OF platform registration.
- Integration role: central pin database for QDU1000 board DTs; pinctrl state nodes ultimately select functions from these group tables.
- Risks:
  - Manual arrays are extensive and repetitive; mismatches between `*_groups[]`, `qdu1000_functions[]`, and `qdu1000_groups[]` are easy to introduce.
  - The defined `UFS_RESET` macro appears unused while no `UFS_RESET` pin is present in `qdu1000_pins`, so this file differs from nearby Qualcomm templates and may confuse maintenance.
  - Many GPIOs are left as blank groups; accidental DT references to nonexistent functionality will fail only at integration time.
- Study notes: QDU1000 is a good example of a large but still conventional MSM TLMM table, with heavy reuse of the same register bit layout and a broad mux namespace spanning networking, DDR test, and QUP blocks.
