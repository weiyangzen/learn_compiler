# Research: sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda_spi.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda_spi.c`
Purpose: SPI HDA binding for TAS2781 with SPI-specific register-access quirks, control setup, firmware loading, and PM behavior.

Important symbols/configuration:
- SPI-specific regmap:
  - `tasdevice_ranges[]` and `tasdevice_regmap` configure paged/windowed addressing.
  - `TAS2781_SPI_MAX_FREQ` limits bus speed to 4 MHz.
- SPI access quirks:
  - `tasdevice_spi_dev_read()` and `tasdevice_spi_dev_bulk_read()` handle the extra dummy byte required for non-book-0 or page>1 reads.
  - `tasdevice_spi_dev_update_bits()` reads with that same quirk before write-modify-write.
  - `tasdevice_spi_change_chn_book()` only supports changing the selected book for the current indexed device; other channels return `-EXDEV`.
- Reset path:
  - `tas2781_spi_reset()` uses shared reset GPIO if present, otherwise writes software reset.
- Firmware bootstrap:
  - `tascodec_spi_init()` builds `rca_binaryname`, initializes CRC8 table, stores codec pointer, and requests RCA firmware asynchronously.
  - `tasdev_fw_ready()` parses RCA firmware, adds controls, loads DSP binary named `TAS2XXX%04X-%01d.bin`, resets the amp before firmware download, loads program 0, and applies calibration.
- ACPI parsing:
  - `tas2781_read_acpi()` reads `ti,dev-index`, maps SPI chip-select to component index, and only grabs shared reset GPIO for index 0.
- ALSA controls:
  - SPI has custom get/put implementations using the SPI-aware register helpers for analog/digital volume and force-fwload.
  - Control names are built per speaker index in `tas2781_hda_spi_prf_ctl()`, `tas2781_hda_spi_snd_ctls()`, and `tas2781_hda_spi_dsp_ctls()`.
- Component binding mirrors the I2C model but uses `tascodec_spi_init()` and hard-codes `catlog_id = HP`.
- PM:
  - runtime suspend stops tuning and invalidates cached book/config.
  - system resume force-resumes PM, checks `TAS2781_REG_CLK_CONFIG`; if the chip looks reset, it reloads firmware/program state before resuming tuning.

Dependencies/integration:
- Depends on SPI core, custom regmap setup, TI TAS common firmware/load helpers, HDA component framework, runtime PM, and shared TAS2781 HDA helpers.

Risks/study notes:
- The SPI read dummy-byte rule is the key hardware-specific behavior; any register access path bypassing these helpers is suspect.
- `catlog_id` is fixed to `HP` here, so calibration GUID selection is simpler but more rigid than I2C.
- Control templates (`tas2781_snd_ctls`, `tas2781_prof_ctl`, `tas2781_dsp_ctls`) are mutable static objects whose `.name` fields are reassigned before instantiation; that is workable but shared-state heavy.
- Probe only accepts `TXNW2781` naming, so SPI support is narrower than I2C.
