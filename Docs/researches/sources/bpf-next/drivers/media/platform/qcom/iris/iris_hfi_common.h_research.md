# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_common.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_common.h`
- Purpose: central HFI ABI surface shared by both protocol generations.
- Important symbols/config: packet port/payload/host-flag enums, colorspace enums, `iris_hfi_command_ops`, `iris_hfi_response_ops`, and `struct hfi_subscription_params` used heavily by gen2 PSC/property subscriptions.
- Dependencies/integration: included from core, buffer, gen1/gen2 command and response layers.
- Risks/study notes: this is the main abstraction boundary between generic instance code and protocol-specific backends; differences between gen1 and gen2 are intentionally hidden behind `hfi_ops`.
