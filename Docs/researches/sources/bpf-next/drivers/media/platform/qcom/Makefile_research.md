# Research: sources/bpf-next/drivers/media/platform/qcom/Makefile

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/Makefile`
Purpose: Top-level Qualcomm media platform Makefile.

Important symbols/configuration: Unconditionally descends into `camss/`, `iris/`, and `venus/` via `obj-y`.

Dependencies/integration: Delegates feature gating to child Makefiles/Kconfig rather than this file.

Risks: None beyond build inclusion behavior.

Study notes: Simple dispatcher; real object selection happens below.
