# Research: sources/bpf-next/sound/soc/intel/common/sof-function-topology-lib.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/common/sof-function-topology-lib.c`
Purpose: builds a list of per-function SOF topology files for Intel SoundWire cards by inspecting active DAI links on a `snd_soc_card`.

Important symbols/configuration: local `enum tplg_device_id`, `SDCA_DEVICE_MASK`, and exported `sof_sdw_get_tplg_files()`. It parses `mach->sof_tplg_filename` for the platform prefix, classifies DAI links by name substring (`SimpleJack`, `SmartAmp`, `SmartMic`, `dmic`, `iDisp`), synthesizes filenames, and verifies they exist with `firmware_request_nowarn()`.

Dependencies/integration: depends on ASoC card/link iteration, `snd_soc_acpi_mach` and `mach_params`, and firmware loading. Intended to support “separated topology” deployments where a single machine description is assembled from multiple sub-topologies.

Risks/study notes: classification is string-based, so naming drift in DAI links breaks topology discovery. Unsupported links return `0` unless `best_effort` is set, which means failure can look like “no separated topology available” rather than an error. The `sscanf("sof-%3s-*.tplg", ...)` pattern is strict and only keeps a 3-char platform token.
