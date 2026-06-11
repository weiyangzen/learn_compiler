# Research: sources/bpf-next/sound/soc/codecs/tas2783-sdw.c

Source group: `group-004322-a3f36f5bf602`
Grouped report: `Docs/researches/groups/group-004322-a3f36f5bf602_research.md`

## `sources/bpf-next/sound/soc/codecs/tas2783-sdw.c`
- Purpose: SoundWire/SDCA ASoC driver for a single TAS2783 smart amplifier, including firmware download, calibration retrieval from EFI, SDCA regmap configuration, runtime PM, and stream/power sequencing.
- Important symbols/configuration: `tas2783_prv` is the device state; `tas2783_reg_default[]` and `tas2783_init_seq[]` seed post-download register state; `tas_fw_hdr`/`tas_fw_file` describe the proprietary firmware container; `tas2783_sdca_mbq_size()` defines SDCA multi-byte register widths and effectively the register ABI; `tas_sdw_ops` wires attach/status and port prep behavior.
- Dependencies: Linux SoundWire/SDCA stack (`sdw_*`, `sdca_*`, `sdca_regmap_*`), regmap MBQ backend, ASoC DAI/component APIs, firmware loader, EFI variable API, CRC32, PCI ancestry for firmware naming, and optional utility hooks from `tas25xx_register_misc()`.
- Integration role: on SoundWire attach, the driver builds an SDCA-aware regmap, registers an ASoC component/DAI, resets the part, asynchronously downloads a firmware blob named from PCI subsystem or `link_id`/`unique_id`, optionally applies EFI-backed calibration, then enables playback/capture streams through SoundWire stream configuration and explicit PDE power-state changes.
- Risks: firmware parsing trusts packed binary layout and only does limited structural validation; `tas2783_validate_calibdata()` casts raw bytes to `u32 *`, which is format-sensitive and assumes native endianness/layout; playback hard-fails before firmware download completes; attach/resume ordering is delicate because regcache sync, firmware wait, and SoundWire reattach state all interact.
- Study notes: the most important path is `tas_update_status()` -> `tas_io_init()` -> `tas2783_fw_ready()`. For stream debugging, follow `tas_sdw_hw_params()` and `tas_port_prep()`. For persistent tuning, study the EFI calibration format: magic `2783`, speaker count, timestamp, parameter blocks, trailing CRC32.
