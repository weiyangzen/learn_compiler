# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_core.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_core.h`
- Purpose: defines the global driver core object shared by all sessions and HFI generations.
- Important symbols/config: `enum domain_type` (`ENCODER`, `DECODER`), `struct icc_info`, and especially `struct iris_core`, which aggregates device handles, power resources, queue memory, HFI ops, response state, and per-domain capability arrays.
- Dependencies/integration: pulls in HFI, platform, resource, and state headers; `inst_fw_caps_dec` / `inst_fw_caps_enc` are populated by control initialization and then copied into instances.
- Risks/study notes: `struct iris_core` mixes device-lifetime state, firmware protocol state, and per-session bookkeeping lists, so lock discipline around `core->lock` matters for most control paths.
