# Research: sources/bpf-next/sound/soc/intel/boards/sof_wm8804.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_wm8804.c`
- Purpose: SOF machine driver for WM8804/HifiBerry Digi+ style S/PDIF boards, with optional Up2 GPIO clock-source control.
- Important symbols/config: `struct sof_card_private` tracks two GPIOs and cached sample rate; `sof_wm8804_hw_params()` converts requested sample rate into WM8804 MCLK divider, PLL output, status bits, and optional 44.1/48 kHz oscillator GPIO selection; DMI quirk `SOF_WM8804_UP2_QUIRK` enables GPIO lookup-table installation for Up2 hardware.
- Dependencies/integration: Uses ACPI HID fixup to rename codec instance, one SSP5 BE link, WM8804 codec clock APIs, and board-local GPIO lookup table for `INT3452:01`.
- Risks/study notes: Sample-rate caching skips reprogramming if unchanged. GPIO handling is optional except on the quirked Up2 board, where both lines are treated as required. The card is minimal: no DAPM widgets/routes beyond the BE link.
