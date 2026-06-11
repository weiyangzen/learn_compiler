# Research: sources/bpf-next/drivers/media/common/siano/Makefile

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/siano/Makefile`
- Purpose: object composition for Siano common media drivers.
- Important symbols: `smsmdtv-objs := smscoreapi.o sms-cards.o smsendian.o`; `smsdvb-objs := smsdvb-main.o`; optional `smsir.o` and `smsdvb-debugfs.o` are appended conditionally.
- Dependencies: `CONFIG_SMS_SIANO_MDTV`, `CONFIG_SMS_SIANO_RC`, and `CONFIG_SMS_SIANO_DEBUGFS`.
- Integration role: splits shared transport/core logic (`smsmdtv`) from DVB frontend integration (`smsdvb`).
- Risks: RC and debugfs features are compiled by object list mutation rather than separate modules, so symbol boundaries live inside the same final modules.
- Study notes: `sms-cards.c` belongs to `smsmdtv`, confirming board policy is shared across frontends/transports.
