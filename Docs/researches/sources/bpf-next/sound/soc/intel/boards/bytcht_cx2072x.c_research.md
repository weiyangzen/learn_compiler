# Research: sources/bpf-next/sound/soc/intel/boards/bytcht_cx2072x.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bytcht_cx2072x.c`
- **Purpose:** Baytrail/Cherrytrail DPCM machine driver for Conexant CX2072X, with ACPI-based dynamic codec naming and headset jack binding.
- **Important symbols/config:** `byt_cht_cx2072x_init()` adds GPIO mapping, disables idle bias, sets codec sysclk to external PLL at 19.2 MHz, registers a headset jack, and sets codec BCLK ratio to 50; `byt_cht_cx2072x_fixup()` overrides the default SSP2 TDM setup into 2-channel I2S 24-bit.
- **Dependencies:** ACPI device discovery, GPIO mapping, ASoC, `sst-atom-controls.h` for `MERR_DPCM_*` link indexes, CX2072X codec API.
- **Integration role:** Uses the Atom/SST FE pattern (`media-cpu-dai`, `deepbuffer-cpu-dai`) and one SSP2 BE. Probe rewrites the codec device name based on the actual ACPI HID instance.
- **Risks:** `byt_cht_cx2072x_headset_gpios` references an uninitialized zeroed `acpi_gpio_params`, so correctness depends on the codec/firmware interpreting index 0 as intended. The code mutates static dai-link data at probe time.
- **Study notes:** The ACPI HID-to-runtime-name rewrite pattern repeats in several Baytrail/Cherrytrail drivers and is central to understanding how one source supports many firmware enumerations.
