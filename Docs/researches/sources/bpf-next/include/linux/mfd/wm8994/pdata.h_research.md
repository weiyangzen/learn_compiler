# Research: sources/bpf-next/include/linux/mfd/wm8994/pdata.h

Source group: `group-003783-1e546778dc47`
Grouped report: `Docs/researches/groups/group-003783-1e546778dc47_research.md`

## `sources/bpf-next/include/linux/mfd/wm8994/pdata.h`
Purpose: public platform-data contract for WM8994-family devices, including GPIO defaults, LDO init data, IRQ setup, and large DSP/audio tuning payloads for DRC, EQ, MBC, VSS, enhanced EQ, and microphone detection.

Important symbols/configuration: sizing constants (`WM8994_NUM_LDO`, `WM8994_NUM_GPIO`, `WM8994_NUM_AIF`, `WM8994_DRC_REGS`, etc.); configuration structs such as `wm8994_drc_cfg`, `wm8994_retune_mobile_cfg`, `wm8958_mbc_cfg`, `wm8958_vss_cfg`, `wm8958_enh_eq_cfg`, `wm8958_micd_rate`; and the central `struct wm8994_pdata` with GPIO defaults, LDO data, IRQ base/flags, counts plus pointers to optional config tables, micbias/jack-detect tuning, lineout topology flags, and clocking limits per AIF.

Dependencies: none visible here except types referenced by pointer/value (`regulator_init_data`, `u16`, `bool`) via transitive includes elsewhere.

Integration role: board files or firmware glue fill this structure to describe hardware wiring and optional audio-processing presets consumed by WM8994-family drivers.

Risks: many arrays are pointer-plus-count pairs with no ownership/lifetime notes. Several fields are silicon-family-specific (`WM8958`, `WM1811`) inside one umbrella struct, so partial initialization mistakes are plausible. Comments mention generated register blobs from external WISCE tooling, but the header provides no schema/versioning for those blobs.

Study notes: separate the pdata mentally into four domains: hardware wiring (`gpio_base`, `irq_*`, LDOs, lineout flags), GPIO defaults, optional DSP preset tables, and microphone/jack-detect tuning. `WM8994_CONFIGURE_GPIO` is a sentinel-style flag for zero-valued GPIO defaults.
