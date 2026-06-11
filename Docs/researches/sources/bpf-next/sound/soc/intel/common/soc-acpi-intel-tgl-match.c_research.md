# Research: sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-tgl-match.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-acpi-intel-tgl-match.c`
Purpose: Tiger Lake machine-description database for Intel ASoC/SOF, covering ACPI codec matching and SoundWire link/ADR topologies.

Important symbols/configuration: many `snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, and `snd_soc_acpi_link_adr` definitions encode concrete codec layouts; exported arrays `snd_soc_acpi_intel_tgl_machines[]` and `snd_soc_acpi_intel_tgl_sdw_machines[]` are the main selection tables. `comp_ids`, `link_mask`, `drv_name`, `sof_tplg_filename`, and `tplg_quirk_mask` are the fields that drive matching.

Dependencies/integration: depends on `sound/soc-acpi.h`, Intel match headers, SSP-common codec HIDs, and the SoundWire mockup table header. These tables are consumed by Intel board/machine matching logic to bind the right machine driver and topology for a firmware-described platform.

Risks/study notes: ordering matters heavily because several entries overlap by `link_mask` and rely on detailed ADR matching to disambiguate. Comments show BIOS quirks where all links are enabled, forcing fallback entries with the same mask. The file is essentially policy data; correctness depends on exact ADR literals, endpoint aggregation metadata, and topology filename alignment.
