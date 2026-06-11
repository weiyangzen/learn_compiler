# Research: sources/bpf-next/sound/firewire/motu/motu-transaction.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-transaction.c`
- Purpose: Thin raw register transaction layer plus registration of a FireWire async message address for device-to-host notifications.
- Important symbols: `snd_motu_transaction_read/write()` choose quadlet vs block tcode based on size; `handle_message()` accepts only quadlet writes to the registered offset and stores `motu->msg`; `snd_motu_transaction_register/reregister/unregister()` manage FireWire address handler and program device async address registers.
- Dependencies: FireWire core request/response APIs and `snd_fw_transaction()`.
- Integration role: Foundation for all MOTU protocol register access and for v3 clock-change notification delivery into `motu->hwdep_wait`.
- Risks: Only 4-byte async messages are accepted; unregister writes zeros without checking errors; higher layers depend on `motu->msg` meaning different things over time.
- Study notes: The registered address is in high memory (`0xffffe0000000..ffff`), and bus-reset handling must reprogram the device-side target registers.
