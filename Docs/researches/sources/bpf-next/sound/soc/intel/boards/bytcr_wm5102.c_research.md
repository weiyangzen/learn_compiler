# Research: sources/bpf-next/sound/soc/intel/boards/bytcr_wm5102.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bytcr_wm5102.c`
- **Purpose:** Baytrail machine driver for WM5102, with input/output map quirks, selectable SSP0 vs SSP2 transport, configurable MCLK frequency, and explicit speaker-VDD GPIO control.
- **Important symbols/config:** `quirk` uses `GENMASK`/`FIELD_PREP_CONST` for input-map and speaker-output-map selection plus transport/MCLK flags; `byt_wm5102_prepare_and_enable_pll1()` resets and reprograms FLL1/sysclk based on the sample-rate family; `byt_wm5102_init()` applies DAPM route variants, derives `mclk_freq`, and creates a rich headset jack.
- **Dependencies:** Clock framework, SPI device lookup for WM5102 MFD child infrastructure, GPIO consumer API, Arizona/WM5102 codec clock and jack constants, Atom SST DPCM.
- **Integration role:** Unlike the RT56xx drivers, this one talks to a codec exposed as an MFD child (`wm5102-codec`) and fetches a speaker-power GPIO from the codec-side SPI device, then describes board config through `components`.
- **Risks:** Probe depends on the WM5102 MFD/SPI side having already registered GPIO lookup data; `-ENOENT` is treated as `-EPROBE_DEFER`. Static dai-link mutation still applies. Comments note a deliberate mismatch between link name and actual SSP port because SOF topologies hardcode `"SSP2-Codec"`.
- **Study notes:** Good example of integrating an ASoC machine driver with an MFD codec stack rather than a plain I2C codec component.
