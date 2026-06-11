# Research: sources/bpf-next/drivers/usb/gadget/function/tcm.h

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/tcm.h`
- Purpose: internal structure header for the USB gadget target-core fabric, covering both UAS and BOT transport state.
- Important symbols/configuration: `struct usbg_tpg`, `struct usbg_tport`, `struct usbg_cmd`, `struct uas_stream`, `struct f_uas`, transport flags (`USBG_ENABLED`, `USBG_IS_UAS`, `USBG_IS_BOT`, etc.), stream-count constants, and UAS/BOT altsetting identifiers.
- Dependencies: USB composite/UAS/storage headers plus target core base/fabric APIs.
- Integration role: defines the shared in-memory model linking USB endpoints/requests to target-core sessions (`se_session`, `se_portal_group`, `se_cmd`) for mass-storage over BOT/UAS.
- Risks: command lifetime is complex (`kref`, workqueues, request pointers, shared flag bits, BOT and UAS state in one object); incorrect transport-state transitions would be easy to introduce in implementation code.
- Study notes: `USBG_NUM_CMDS` is derived from SS stream capacity plus one extra command slot, so stream topology and command-table sizing are tightly coupled.
