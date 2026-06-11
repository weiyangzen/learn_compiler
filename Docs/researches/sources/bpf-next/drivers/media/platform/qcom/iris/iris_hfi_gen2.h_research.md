# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2.h`
- Purpose: declares the gen2 protocol wrapper that extends `struct iris_inst` with packet scratch state and subscribed-property snapshots.
- Important symbols/config: `struct iris_inst_hfi_gen2` embeds `struct iris_inst`, reusable `packet` storage, booleans tracking IPSC/OPSC subscription setup, and cached `src_subcr_params` / `dst_subcr_params`.
- Dependencies/integration: `to_iris_inst_hfi_gen2()` is the cast bridge used throughout gen2 command/response code.
- Risks/study notes: because gen2 allocates a larger object and returns `&out->inst`, any code assuming `sizeof(struct iris_inst)` allocation would break.
