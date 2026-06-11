# Research: sources/bpf-next/drivers/usb/gadget/function/ndis.h

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/ndis.h`
- Purpose: small ABI header carrying NDIS power-management and wake-pattern structures used by RNDIS support.
- Important symbols/configuration: `enum NDIS_DEVICE_POWER_STATE`, `struct NDIS_PM_WAKE_UP_CAPABILITIES`, `struct NDIS_PNP_CAPABILITIES`, and `struct NDIS_PM_PACKET_PATTERN`.
- Dependencies: relies on kernel endian types (`__le32`) and is included by gadget RNDIS code.
- Integration role: provides wire-structure layouts for optional `OID_PNP_*` handling paths.
- Risks: no packing annotations beyond field types, so consumers rely on compiler/kernel ABI expectations matching Windows NDIS layouts.
- Study notes: this file is data-definition only; no helpers or validation exist here.
