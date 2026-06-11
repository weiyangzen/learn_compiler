# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qdf2xxx.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qdf2xxx.c`
- Purpose: ACPI-oriented Qualcomm QDF2xxx GPIO-only pinctrl driver. The header comment is the key design note: firmware configures pinmux, so Linux only exposes approved GPIOs via the shared MSM TLMM core.
- Important symbols/configuration:
  - `MAX_GPIOS = 256` and `NAME_SIZE = 8` bound dynamic allocation and GPIO-name generation.
  - `qdf2xxx_pinctrl_probe()` reads ACPI/device properties `num-gpios` and `gpios`, allocates `pins`, `groups`, and per-GPIO names, then fills only approved GPIO entries with TLMM register offsets.
  - Unsupported GPIO indices still get `pins[i].number` and `groups[i].grp.pins` so indices stay aligned.
  - Uses `intr_target_kpss_val = 1`, unlike many DT Qualcomm TLMM drivers that use `3` or `4`.
- Dependencies: `device_property_*` APIs, ACPI match table `QCOM8002`, and the common `msm_pinctrl_probe()` path.
- Integration role: bridges ACPI firmware properties into a synthetic `msm_pinctrl_soc_data` at probe time, avoiding a static SoC table and avoiding duplicate GPIO logic outside `pinctrl-msm`.
- Risks:
  - The driver trusts the `gpios` property contents; it bounds count but does not visibly reject duplicate GPIO numbers or out-of-range entries before indexing `groups[gpio]`/`pins[gpio]`.
  - Because only approved GPIOs get names and register metadata, downstream behavior depends heavily on firmware accuracy.
  - No mux/function tables are populated, by design; callers expecting full pinctrl features would not get them.
- Study notes: this is the outlier in the set. It shows the minimum fields `msm_pinctrl_probe()` needs for GPIO exposure and is useful for understanding what parts of the MSM pinctrl core are optional.
