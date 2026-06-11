# Research: sources/bpf-next/sound/pci/mixart/mixart_core.h

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/mixart/mixart_core.h`
- Purpose: protocol header for miXart firmware messaging, with message IDs, mailbox payload structs, clock/stream/mixer request formats, and exported core APIs.
- Important symbols/configuration: `enum mixart_message_id`; `struct mixart_msg`; protocol structs for connector enumeration, stream group creation/deletion, stream state, timer notify, clock properties, stage format, audio level controls.
- Dependencies: `mixart_uid` and constants from `mixart.h`; mailbox offsets/macros are elsewhere in `mixart_hwdep.h`.
- Integration role: acts as the ABI layer between host driver code and embedded board firmware; all higher-level operations are serialized into these packed structures.
- ABI details: most structs are `__packed`; many fields are fixed-width `u32/u64`; several values are encoded as IEEE-754 bit patterns instead of native floats (`MIXART_FLOAT_*` constants).
- Risks: protocol correctness is brittle because fields, counts, and endianness must exactly match firmware expectations; several comments note “could be an array” while code only uses count 1, so future extension is constrained by current assumptions.
- Study notes: use this as a reference when reading send paths in `mixart.c`, `mixart_hwdep.c`, and `mixart_mixer.c`; it is the clearest map of firmware capabilities.
