# Research: sources/bpf-next/sound/soc/intel/boards/bdw_rt286.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bdw_rt286.c`
- **Purpose:** Broadwell Wildcat Point machine driver for RT286 with multiple FE streams (`System`, `Offload0`, `Offload1`, `Loopback`) and a single SSP0 codec BE.
- **Important symbols/config:** `codec_link_init()/exit()` attach/detach a `Headset` jack to the codec component; `codec_link_hw_params_fixup()` forces 48 kHz stereo 16-bit; suspend/resume clear and restore jack association.
- **Dependencies:** ASoC core, ACPI platform data, RT286 codec headers.
- **Integration role:** Connects several DSP-facing FE pins to one RT286 backend on `i2c-INT343A:00`, which reflects an offload-capable Broadwell topology rather than a minimal single-FE design.
- **Risks:** Probe only sets `name` for non-SOF mode and leaves `driver_name` unchanged/null implicitly. Card state is global/static, so per-instance isolation is limited. Jack restore depends on codec DAI lookup by literal `"rt286-aif1"`.
- **Study notes:** Compared with the RT5650/RT5677 Broadwell drivers, this one is simpler on routing but broader on FE exposure.
