# Research: sources/bpf-next/sound/soc/intel/avs/boards/i2s_test.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/boards/i2s_test.c`
Purpose: loopback/test-board machine driver for SSP/TDM validation without a real external codec. Important symbols are SSP/TDM singularity checks (`avs_mach_singular_ssp/tdm`), dummy codec usage via `snd_soc_dummy_dlc`, and dynamic card naming based on slot/port. Dependencies are the `i2s_test` platform data built in `board_selection.c` and ASoC dummy codec support. Integration role: exposes synthetic AVS I2S test cards for transfer and loopback verification. Risks/study notes: it assumes exactly one SSP and one TDM slot per test instance; multi-slot/multi-SSP test configurations are rejected here even if the module parameter parser accepted them.
