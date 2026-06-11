# Research: sources/bpf-next/include/linux/scmi_imx_protocol.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/scmi_imx_protocol.h`
Purpose: NXP i.MX SCMI vendor-extension protocol definitions. It declares protocol IDs, vendor strings, notification payloads, and operation tables for BBM, misc control, low-power mode management, and CPU control.
Key symbols: `SCMI_PROTOCOL_IMX_*`, `SCMI_IMX_VENDOR/SUBVENDOR`, ops tables like `scmi_imx_bbm_proto_ops`, `scmi_imx_misc_proto_ops`, `scmi_imx_lmm_proto_ops`, `scmi_imx_cpu_proto_ops`, notification structs, and LMM state/info definitions.
Integration / risks / study notes: this is a protocol contract header, so structure layout and constant values are externally significant to SCMI driver implementations. The function-pointer ops pattern implies protocol instances are registered elsewhere; users must match the exact per-protocol payload/state semantics described here.
