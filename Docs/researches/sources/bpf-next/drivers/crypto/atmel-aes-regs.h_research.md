# Research: sources/bpf-next/drivers/crypto/atmel-aes-regs.h

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-aes-regs.h`
- Purpose: pure register-definition header for the Atmel AES engine, covering control/mode/status registers, key/data/IV windows, GCM/XTS/EMR extensions, and hardware version offset.
- Important symbols/configuration: `AES_MR_*` mode bits encode cipher direction, key size, opmode, and transfer mode; `AES_INT_DATARDY`, `AES_INT_TAGRDY`, and underrun status codes drive IRQ handling; GCM-specific offsets (`AES_AADLENR`, `AES_CLENR`, `AES_GHASHR`, `AES_TAGR`, `AES_GCMHR`) and XTS tweak registers (`AES_TWR`, `AES_ALPHAR`) reveal feature breadth.
- Dependencies: standard bit macros only.
- Integration role: consumed by `atmel-aes.c` as the hardware programming interface.
- Risks: several macros encode literal field positions with no type safety; misuse of `*_MASK`/`*_OFFSET` pairs would silently program wrong modes.
- Study notes: the presence of `AES_MR_OPMOD_GCM`, `AES_MR_OPMOD_XTS`, and `AES_EMR_*` explains why the implementation file supports AEAD GCM and SPLIP authenc on newer revisions.
