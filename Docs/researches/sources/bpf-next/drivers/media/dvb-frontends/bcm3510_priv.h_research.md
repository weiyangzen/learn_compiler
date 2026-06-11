# Research: sources/bpf-next/drivers/media/dvb-frontends/bcm3510_priv.h

Source group: `group-002107-d38330f147a0`
Grouped report: `Docs/researches/groups/group-002107-d38330f147a0_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/bcm3510_priv.h`
- Purpose: private BCM3510 protocol description header.
- Important symbols/config:
  - `bcm3510_register_value` union maps many registers onto bitfields.
  - HAB command structs define acquire, tune, BERT, status, version, and AGC-control messages.
  - Firmware compatibility constants `BCM3510_DEF_*_VERSION`.
- Dependencies: none beyond basic types/macros; consumed heavily by `bcm3510.c`.
- Integration role: acts as the wire-format description for the firmware-driven acquisition processor and direct register access.
- Risks:
  - Bitfield layout is compiler/endianness sensitive in general; kernel code often relies on specific targets, but this remains subtle.
  - Packed structs and bitfields mirror hardware/firmware ABI exactly, so accidental edits are high-risk.
- Study notes: `CMD_*`/`MSGID_*` pairs are more important than the raw register union when tracing runtime behavior.
