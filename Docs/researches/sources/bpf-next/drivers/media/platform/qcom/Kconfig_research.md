# Research: sources/bpf-next/drivers/media/platform/qcom/Kconfig

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/Kconfig`
Purpose: Top-level Qualcomm media platform Kconfig aggregator.

Important symbols/configuration: Only three `source` lines include `camss`, `iris`, and `venus` subdirectories.

Dependencies/integration: This is the menu entry point under `drivers/media/platform/qcom`.

Risks: None in logic; changes here affect build visibility only.

Study notes: The file exists mainly to wire subsystem-local Kconfigs into the media build.
