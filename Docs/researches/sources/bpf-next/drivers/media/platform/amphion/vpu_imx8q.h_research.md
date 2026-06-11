# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_imx8q.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_imx8q.h`
- Purpose: register/offset definitions and the firmware-visible `vpu_rpc_system_config` layout for i.MX8Q integration.
- Important symbols/config: SCB/MFD/cache base constants, IRQ pin constants, media-IP dimension constants, and prototypes for setup/reset/boot/feature checks.
- Dependencies/integration: consumed by SoC glue and both RPC backends when laying out firmware shared configuration.
- Risks/study notes: constants are hardware ABI; `vpu_rpc_system_config` is large and field order-sensitive for firmware consumption.
