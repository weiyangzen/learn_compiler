# Research: sources/bpf-next/sound/soc/codecs/tas2781-fmwlib.c

Source group: `group-004321-683f689c21d5`
Grouped report: `Docs/researches/groups/group-004321-683f689c21d5_research.md`

## `sources/bpf-next/sound/soc/codecs/tas2781-fmwlib.c`
- Purpose: firmware/calibration/RCA parser and loader for TAS2781-family devices, including version-dependent DSP binary parsing, block execution, CRC handling, calibration application, and profile/program/config switching.
- Key symbols: large block-type constant set; mapping tables for PPC versions; `tasdevice_rca_parser()`, `tasdevice_dsp_parser()`, `tas2781_load_calibration()`, `tasdevice_process_block()`, `tasdevice_select_cfg_blk()`, `tasdevice_select_tuningprm_cfg()`, checksum helpers for YRAM/PRAM, and calibration helpers like `tas2781_cali_preproc()`.
- Dependencies: request_firmware, CRC8, unaligned access helpers, regmap-backed callbacks stored in `tasdevice_priv`, and TAS2781 structure definitions from `<sound/tas2781.h>`.
- Integration role: exported `SND_SOC_TAS2781_FMWLIB` symbols used by higher-level TAS2781 drivers to parse TI binary formats and push program/config/calibration data to one or more amps.
- Risks: parser complexity is high and heavily version-switched. A visible bug is in `fw_parse_variable_header_kernel()`: config sizes are filled in a loop bounded by `nr_programs`, not `nr_configurations`. Another visible issue is `tasdevice_select_tuningprm_cfg()` computing `status` but returning `prog_status`, so part of its load result is lost.
- Study notes: this is the core of the TAS2781 stack. The main things to track are: which firmware format path was selected, how block types map to device indices, and when calibration data is overlaid after config loads.
