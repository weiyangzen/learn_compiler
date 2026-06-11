# Research: sources/bpf-next/sound/soc/codecs/rt1320-sdw.h

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1320-sdw.h`
- Purpose: shared definitions for RT1320/RT1321 SDCA SoundWire driver, including device IDs, SDCA entities/controls, firmware protocol structs, power-state enums, and the private runtime struct.
- Important symbols/config: defines firmware/patch filenames and address ranges (`RT1320_FW_PARAM_ADDR`, `RT1320_DSPFW_STATUS_ADDR`, RT1321 equivalents), SDCA entity IDs for amp/mic functions, `struct rt1320_datafixpoint` and `struct rt1320_paramcmd` for DSP parameter exchange, and `struct rt1320_sdw_priv` holding regmaps, calibration state, firmware state, work item, and BRA message.
- Dependencies/integration: consumed throughout `rt1320-sdw.c`; includes SoundWire internals via `../../../drivers/soundwire/bus.h` because the driver directly uses `struct sdw_bpt_msg`/section APIs.
- Risks: inclusion of an internal kernel header (`bus.h`) couples the driver to SoundWire core internals; the private struct carries many long-lived state flags, so resume/reattach logic must keep them coherent.
- Study notes: this header is the key to decoding the driver’s firmware RPC flow and silicon-version branching; the explicit address constants show that DSP FW interaction uses memory-mapped parameter mailboxes rather than only standard SDCA controls.
