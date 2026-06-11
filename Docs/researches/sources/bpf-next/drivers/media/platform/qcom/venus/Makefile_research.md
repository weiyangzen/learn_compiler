# Research: sources/bpf-next/drivers/media/platform/qcom/venus/Makefile

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/Makefile`
- Purpose: object composition for the Venus core, decoder, and encoder modules.
- Important symbols/configuration: `venus-core-objs` bundles infrastructure (`core.o`, `firmware.o`, `hfi*.o`, PM/debug/platform files), while `venus-dec-objs` and `venus-enc-objs` build session-facing codec nodes.
- Dependencies/integration: ties the HFI transport/parser/platform layers into the single `venus-core.o` aggregation used by `CONFIG_VIDEO_QCOM_VENUS`.
- Risks/study notes: file grouping is a useful architectural map; platform buffer logic currently comes from `hfi_plat_bufs_v6.o`, implying newer sizing rules are factored separately from generic helpers.
