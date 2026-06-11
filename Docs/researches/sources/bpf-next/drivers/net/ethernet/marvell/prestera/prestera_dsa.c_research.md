# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_dsa.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_dsa.c`
- Purpose: parses and builds the 16-byte Prestera DSA tag used on packets to/from the CPU.
- Important symbols/config: word/field masks (`PRESTERA_DSA_W0_*`..`W3_*`) describe the wire layout; `prestera_dsa_parse()` only accepts `PRESTERA_DSA_CMD_TO_CPU` with all three extension bits set; `prestera_dsa_build()` emits a `FROM_CPU` tag.
- Dependencies: uses Linux bitfield helpers (`FIELD_GET`, `FIELD_PREP`) and endian conversion helpers.
- Integration role: this is ABI-relevant packet tooling for RX/TX paths, translating raw DSA headers into `struct prestera_dsa` fields (`vlan`, `hw_dev_num`, `port_num`, `cpu_code`).
- Risks: buffer casting assumes 4-byte aligned 16-byte input/output; parser is strict and returns `-EINVAL` for unsupported command/extensions; build path currently fills only device/port/extension fields, not VLAN or CPU-oriented metadata.
- Study notes: `hw_dev_num` and `vid` are reconstructed from split fields across words, so hardware format understanding depends on both low and high field fragments.
